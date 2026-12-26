# QRコード日本語TTS試作 — sanoTTS ja-nano

## 結論
- 日本語モデル ja-nano は 110,143パラメータ / 203,380バイト（front_q8.bin 99,216B int8 + dsp_decoder.npz 104,164B f16、CC0、24kHz）。
  英語QR版（8,979パラメータ / 2,795B）の約12倍のパラメータ数で、1枚には到底入らない。
- gzip圧縮で182,485B、xzで177,400B。重みはほぼランダム（バイトエントロピー約7.4〜7.6 bit）で、汎用圧縮は約11%しか効かない。
- Version 40-L QRに1枚2,900Bずつ収めると **63枚**（gzip）。xzなら62枚、無圧縮なら71枚。
- 英語版と同じ2.49bit/paramまで再量子化できれば約34KB → **13枚**。4bitなら20枚、2bitなら10枚。
  ただしこれは再学習・枝刈り込みの話で、単純な丸めでは音質が崩れる見込み（英語版でもWER 6.09%→11.04%に悪化）。
  1枚に収めるには約9kパラメータ級の日本語モデルを別途学習する必要がある。

## 成果物
- `demo.html` — ブラウザで開くデモ。63枚分のペイロード埋め込み、復元+SHA-256検証、仮読み上げ（speechSynthesis）。
- `qr/ja-nano_01-of-63.png` 〜 `63-of-63.png` — 実モデルをgzip分割したQR（各Version 40-L、ヘッダ `SNTJA1|nn/63|`）。
- `qr/contact-sheet-first12.png` — 最初の12枚の一覧。
- `work/` — 取得したモデル実物とマニフェスト（SHA-256は公式READMEと一致確認済み）。

## 未完・正直な境界線
- ja-nanoのブラウザ推論ランタイムは公式未提供（web/voicesに日本語なし。Python版は sanotts[piper]、日本語音素化はPiper japanese方式）。
  そのためデモの読み上げはブラウザ標準音声の仮実装。モデル音声再生には snt_nano ランタイム+日本語音素化の移植が必要。
- QRの実機スキャン検証は未実施。Version 40・誤り訂正Lは非常に密で、スマホカメラでは読み取りが厳しい可能性がある。
- ja-nanoの音質指標（WER/UTMOS）は公式未公表。英語nano（110k）でWER約3.9%・UTMOS約4.2だが、日本語は未測定。

## 出典
- https://github.com/Ampixa/sanoTTS （qr/README.md、README.md）
- https://huggingface.co/ampixa/sanoTTS （ja-kokoro-nano/）
# QRコード音声合成を自分で作る — ステップバイステップガイド

Ampixa Labs の **sanoTTS** 方式（音声合成モデルの重みをQRコードに入れる）を、
自分の手で再現・応用するための手順書です。
2026-12-26 の試作（英語版QR 1枚／日本語版QR 63枚）の実測値を土台にしています。

先に結論だけ言うと、難易度は3段階あります。

| やりたいこと | 難易度 | 目安 |
|---|---|---|
| 既存モデルをQRに入れて配る | ★☆☆ | 半日。Python数十行 |
| ブラウザでモデル本来の声を鳴らす | ★★☆ | 1〜2日。公式ランタイムの組み込み |
| 自分の声のモデルを学習してQR 1枚化 | ★★★ | 数週間〜。蒸留＋枝刈り＋量子化の研究仕事 |

---

## 1. 全体像 — 何がQRに入り、何が外にあるか

いちばん大事な理解はここです。**QRコードに入っているのは「声のモデルデータ」だけ**で、
音声合成の仕組み全体ではありません。

### QRの中（英語版・実測）

- 声モデル **8,979パラメータ**＋DSPシンセの位相定数80個 = **2,795バイト**
  （2.49ビット/パラメータ、Version 40-L QR 1枚）
- 内訳: 音素埋め込み1,544 / トークンエンコーダ（ConvNeXt-1D ×2、d=24）2,832 /
  継続時間予測25 / 音素内位置エンコーダ96 / 音響フレームネット2,832 /
  音響制御ヘッド1,650（ピッチ f0・有声/無声・40調波帯域＋24ノイズ帯域を直接予測）
- 復元すると標準形（SNT1、float16重み）18,342バイトになる
- 発音規則（英文→音素、SGF3形式）も別途 **2,795バイト＝QRもう1枚**
  （546ルール＋強勢32＋例外190）。合計QR 2枚・5,590バイトで任意の英文が読める

### QRの外

- **推論ランタイム**: パラメータを持たないDSP計算コード
  （`tiny_voice.js` / `nano_dsp.js`、約90KBのJS。Python版 `nano_tiny.py`、C版 `snt_tiny.c` もある）
- **音素化（テキスト→音素）**: 英語は本来 espeak-ng（ブラウザ版WASM約11.6MB）。
  SGF3発音規則QRはこれを2,795バイトに置き換えたもの。
  音素IDを直接渡せば音素化自体が不要になる

つまり「QRを読み取れば声が出る」のではなく、
**「QRから重みを復元し、外にあるランタイムで推論すると声が出る」**。
公式READMEもこれを "Honest boundary"（正直な境界線）として明記しています。

### なぜ文章の長さによらないのか

QRに入っているのは音声データではなく**変換器の重み**なので、
読み上げる文章が長くても短くてもQRの大きさは変わりません。
逆に、声を変えたければ重みを変える＝QRを差し替える、ということになります。

### 音質の目安（公式・英語200文、Qwen3-ASR / UTMOS22）

| モデル | パラメータ | サイズ | WER（誤認識率） | 自然さ |
|---|---:|---:|---:|---:|
| nano（通常版） | 110,143 | 203KB | 3.89% | 4.19 |
| 26k版 | 26,435 | 53.3KB | 4.23% | 3.69 |
| 9k版（16bit） | 8,979 | 18.3KB | 6.09% | 2.92 |
| **9k版 QR** | **8,979** | **2,795B** | **11.04%** | **2.46** |

QR版は「粗いが聞き取れる」水準。9語に1語くらい誤認識されます。
実用なら203KBのnano版、ロマンならQR版、という住み分けです。

---

## 2. 準備 — ツールとモデル入手

### 必要なもの

- Python 3.10+（numpy）
- QR生成: `segno`（純Python、依存なし）
- ブラウザデモを作るなら Node.js（検証用）とモダンブラウザ
- 公式コード一式（ランタイム・QRデコーダ）

### コマンド

```bash
# 作業フォルダ
mkdir qr-tts && cd qr-tts

# 公式リポジトリ（ランタイム・qr/ フォルダのデコーダ・公式QR PNG入り）
git clone https://github.com/Ampixa/sanoTTS.git

# Pythonパッケージ
pip install segno numpy
pip install sanotts            # 推論ランタイム（MIT、numpyのみ）
pip install "sanotts[ja]"      # 日本語 ja-nano を使う場合
pip install "sanotts[piper]"   # 110k nano各言語＋英語音素化
```

> 外部コードを実行する前に中身を確認するのが原則です。
> sanoTTS のランタイムはネットワーク送信・eval を含まないことを試作時に確認済みですが、
> バージョンが変われば再確認してください。

### まず公式QRで遊んでみる（最速の体験）

```bash
cd sanoTTS
# QR PNGから重みを復元してSHA-256検証（ネットワーク不要）
python3 qr/qr_to_tts.py --inspect qr/sanotts_9k_qr.png

# QRから直接合成してWAV保存（英文→音素はpiper経由）
pip install "sanotts[piper]" opencv-python-headless
python3 qr/qr_to_tts.py qr/sanotts_9k_qr.png \
  "Every weight of this voice fits inside a single QR code." -o out.wav
```

スマホで公式QR（`qr/sanotts_9k_qr.png`）を読み取ると
`ampixa.com/Q#<重み>` が開き、URLの `#` 以降（サーバーに送られない部分）から
重みを復元してブラウザでしゃべります。これが完成形のイメージです。

### 日本語モデル ja-nano の入手

```bash
# Hugging Face から取得（ja-nano は CC0）
pip install huggingface_hub
huggingface-cli download ampixa/sanoTTS --include "ja-kokoro-nano/*" \
  --local-dir ./ja-nano
ls -la ja-nano/ja-kokoro-nano/
# front_q8.bin（99,216B, int8）+ dsp_decoder.npz（104,164B, f16）= 203,380B
```

---

## 3. 既存モデルをQRに入れる手順

ここが「自分で作る」の第一歩で、いちばん確実に成功する部分です。

### 考え方

1. モデルファイルを1つのバイト列に連結する
2. gzip圧縮する（ただし重みはほぼランダムで、実測では約11%しか縮まない。
   ja-nano: 203,380B → 182,485B。xzでも177,400B）
3. QR 1枚の容量（Version 40-L、バイナリで最大2,953バイト）に収まるよう分割する。
   実用上は本文2,900バイト＋ヘッダ15バイト＝2,915バイト/枚が安全
4. 各断片に `識別子|番号/総数|` のヘッダを付けてQR化する
   （読み取り側が順序を復元し、欠けを検出できるように）

### 実際に動くPythonコード

試作で使ったものと同等で、ja-nano実物（203,380B）で **63枚** になることを確認済みです。

```python
#!/usr/bin/env python3
"""モデルファイルをgzip圧縮・分割してQRコードPNG群にする。"""
import gzip
import hashlib
import math
import os
import sys

import segno  # pip install segno

BODY = 2900  # QR 1枚あたりの本文バイト数（ヘッダ込みで2,915B < 上限2,953B）


def model_to_qrs(model_path: str, out_dir: str, tag: str = "SNTJA1") -> int:
    raw = open(model_path, "rb").read()
    blob = gzip.compress(raw, compresslevel=9)
    n = math.ceil(len(blob) / BODY)
    os.makedirs(out_dir, exist_ok=True)
    for i in range(n):
        part = blob[i * BODY:(i + 1) * BODY]
        payload = f"{tag}|{i + 1:03d}/{n:03d}|".encode() + part
        qr = segno.make(payload, error="l", boost_error=False)
        qr.save(f"{out_dir}/qr_{i + 1:03d}-of-{n:03d}.png", scale=8, border=2)
    print(f"raw={len(raw)} gzip={len(blob)} qr={n}")
    print(f"sha256={hashlib.sha256(raw).hexdigest()}")
    return n


if __name__ == "__main__":
    model_to_qrs(sys.argv[1], sys.argv[2])
```

```bash
# 日本語モデルを連結してQR化（63枚できる）
cat ja-nano/ja-kokoro-nano/front_q8.bin \
    ja-nano/ja-kokoro-nano/dsp_decoder.npz > model-bundle.bin
python3 model_to_qrs.py model-bundle.bin qr-ja/
ls qr-ja/ | wc -l   # → 63
```

### 復元側（読み取った断片からモデルに戻す）

```python
import gzip
import hashlib


def qrs_to_model(payloads: list[bytes]) -> bytes:
    """QRから読んだペイロード一覧（順不同可）からモデルを復元する。"""
    parts = {}
    total = None
    for p in payloads:
        header, body = p.split(b"|", 2)[0:2], p.split(b"|", 2)[2]
        # header = [b'SNTJA1', b'001/063']
        idx, total = (int(x) for x in header[1].split(b"/"))
        parts[idx] = body
    assert len(parts) == total, f"欠けています: {len(parts)}/{total}"
    blob = b"".join(parts[i] for i in range(1, total + 1))
    raw = gzip.decompress(blob)
    print(f"restored={len(raw)} sha256={hashlib.sha256(raw).hexdigest()}")
    return raw
```

復元後にSHA-256が生成時と一致すれば、ビット単位で完全復元できています。
試作デモ（`demo.html`）ではこの検証をブラウザ内で行っています。

### 注意点

- **Version 40-L は非常に密**（177×177モジュール）で、スマホカメラでの実機スキャンは
  厳しい可能性があります。試作ではPNGデコード（jsQR）での読み戻し検証までで、
  実機スキャンは未検証です。印刷するなら大きく（10cm角以上）、
  誤り訂正レベルを上げる（M/Q）代わりに枚数を増やす判断もあり得ます。
- バイナリをそのままQRに入れる方式のほか、公式英語版は
  URL文字列（英数字モード＋Base43）として符号化しています。
  「読み取るとそのままWebページが開く」体験が欲しければURL方式、
  枚数を最小化したいだけならバイナリ方式が有利です。

---

## 4. ブラウザで鳴らす手順

試作の `demo-en.html`（単一HTML 166KB、オフライン可）が完成形です。
仕組みは4つの部品の組み合わせです。

```
英文テキスト
  │ ① 音素化（sgf3.js: SGF3発音規則 2,795B を復元して使用）
  ▼
音素ID列
  │ ② 声モデル推論（tiny_voice.js: QRから復元した8,979パラメータ）
  ▼
フレームごとの音響パラメータ（ピッチ・有声/無声・帯域エネルギー）
  │ ③ DSP合成（nano_dsp.js: 調波＋ノイズシンセサイザ、24kHz）
  ▼
PCM波形 → WebAudioで再生 / WAV保存
```

### 自分で組み立てる手順

1. **部品を集める**: 公式リポジトリから `qr/snq1.js`（QRペイロード→重み復元）、
   `web/tiny_voice.js`、`web/nano_dsp.js` を取得。
   発音規則は ampixa.com/Q の `sgf3.js`。
   いずれも実行前に中身を確認すること（試作時は fetch/eval/送信なしを確認済み）。
2. **ペイロードを埋め込む**: QRに入れたのと同じバイト列を
   Base64等でHTML内に埋め込む（QR画像そのものも表示すると「QRから声が出る」感が出る）。
   本来はQRスキャンで得るデータを、デモでは最初から持たせている形。
3. **初期化で検証**: 復元した重みのSHA-256を照合してから有効化する。
4. **合成と再生**: テキスト→音素ID→推論→PCM→`AudioContext` で再生。
   WAV保存はPCMに44バイトのWAVヘッダを付けてBlobダウンロード。

### 検証のコツ

ブラウザで目視する前に、Nodeで合成だけ回すと切り分けが楽です。
試作では「Hello world…」→ 3.85秒@24kHz、peak 0.223 を確認してから
HTMLに組み込みました。音が出ない原因の大半は
「音素化」「重み復元」「WebAudioの自動再生制限」のどれかです。

### 日本語版でできなかったこと

ja-nano のブラウザ推論ランタイムは公式未提供です
（Python版は `sanotts[ja]`、音素化はPiper japanese方式）。
そのため試作 `demo.html` の読み上げはブラウザ標準音声（speechSynthesis）の仮実装で、
**QR収容と復元検証は実モデルで完了、モデル本来の声での再生は未完**です。
日本語で鳴らすには snt_nano ランタイム＋日本語音素化のJS移植が次段階になります。

---

## 5. 自分の声モデルを作る場合

ここからが本当の「作る」です。公式の9kモデルは、大きな教師モデルからの
**蒸留（distillation）** で作られたと考えられる構成です
（教師はPiper/Kokoro系の声。公式READMEに教師データの記載あり）。

### 流れ

```
① 教師の用意      既存TTS（Piper/Kokoro等）か、自分の録音コーパス
② 蒸留学習        小さい生徒モデル（d=24程度のConvNeXt-1D）に
                  教師の音響パラメータ（ピッチ・帯域エネルギー等）を真似させる
③ 枝刈り          使われていない音素スロット除去（公式は97スロットを
                  21バイトのビットマスクで省略）、重要度の低い重みの削減
④ 量子化          float16 → 約2.49ビット/パラメータへ。
                  単純な丸めでは音質が崩れる（英語版WER 6.09%→11.04%）ため
                  量子化を意識した再学習（QAT）が前提
⑤ QR化            第3章の手順そのまま
```

### 現実的な難易度とGPU

- **モデル自体は小さい**（9k〜110kパラメータ）ので、学習に24GB級GPUは不要です。
  消費者向けGPU（8〜12GB）で十分、110k級ならCPUでも時間をかければ回ります。
  重いのは教師側の音声生成とデータ前処理です。
- **本当に難しいのは④の量子化と、9kまで削って聞き取れる声を保つこと**。
  ここは圧縮技術というより、モデル設計＋蒸留レシピの工夫の領域です。
  公式が「2,795バイトQRは極端な圧縮の実証（技術ギミック）」と位置づけている通り、
  1枚化は研究寄りの挑戦です。
- 現実的な落とし所は **26k〜110kパラメータ（53〜203KB）**。
  QRなら19〜63枚ですが、マイコン（ESP32-S3、実時間の2.6倍速）や
  ブラウザで実用音質（WER約4%）が得られます。
  「QR何枚まで許せるか」で目標サイズを決めるのがおすすめです。

### 自分の声でやる場合の追加作業

- 録音: 最低でも数十分〜数時間のクリーンな読み上げ＋テキスト対応付け
  （強制アラインメント）。ここが一番手間です。
- 教師を自分の声のTTS（既存の音声クローン等）にして蒸留する手もありますが、
  ライセンスと品質の確認が必要です。

---

## 6. 日本語でやる場合の壁と選択肢

実測が示す壁はシンプルで、**日本語モデルが大きい**ことです。

| 方式 | サイズ | QR枚数 | 状態 |
|---|---:|---:|---|
| ja-nano そのまま（gzip） | 182KB | **63枚** | 収容・復元検証済み |
| 2.49bit/paramへ再量子化 | 約34KB | **13枚** | 要・再学習。音質劣化見込み |
| 4bit量子化 | 約55KB | 20枚 | 要・再学習 |
| 2bit量子化 | 約28KB | 10枚 | 要・再学習。劣化大 |
| 9k級日本語モデルを新規学習 | 2.8KB | **1枚** | 未存在。研究課題 |

選択肢は3つです。

1. **63枚を受け入れる**: ポスターや冊子にQRを並べる展示形式なら成立します。
   ただしブラウザ再生にはランタイム移植（第4章）も必要です。
2. **再量子化で13枚を目指す**: 110kモデルを保ったままビット数を落とす。
   QAT込みの再学習が要り、音質がどこまで保つかはやってみないと分かりません。
3. **9k級日本語モデルを新規学習する**: 英語9kと同じ土俵。
   日本語は音素体系が比較的単純（母音5つ）なので、英語より小さくできる可能性はありますが、
   ピッチアクセントの扱いが課題になります。誰もやっていない領域なので、
   できればそれ自体が成果になります。

なお日本語の音素化（漢字かな交じり→読み・アクセント）は英語のSGF3のような
2.8KB規則では済まず、形態素解析辞書が別途必要です。
「QR 1枚で任意の日本語文」は、声モデルと音素化の両方で壁があります。
かな入力や音素ID直接入力に割り切れば、声モデル側だけの問題にできます。

---

## 7. ライセンス注意点

公開・配布する前に必ず確認してください（2026-12-26時点の公式README記載）。

- **sanoTTS プロジェクト全体: GPL-3.0-or-later**
  - 推論ランタイム（`mcu/src/snt_*.c`、`mobile/`、コアPythonランタイム）は **MIT**
  - それ以外（espeak-ng G2P移植、学習ツール等）は GPL-3.0
  - 商用利用は Ampixa Labs への問い合わせが案内されています
- **声モデルごとにライセンスが違う**:
  - `ja-nano`: **CC0**（自由に使える。今回の試作がこれ）
  - `zh-nano`（BZNSYP）、`ko-nano`（KSS）、`he-nano`（SASpeech）、
    `th-nano`（Vaja）などは **非商用限定**
  - 英語9k QRモデルの個別条件は公式READMEで要確認
- 自分で作ったデモを公開する場合:
  - ランタイム（MIT）の出典明記
  - GPL部分のコードを取り込むなら、自分のコードもGPL-3.0で公開する義務が生じます
  - モデルデータの再配布可否は声ごとのライセンスに従う

試作リポジトリ（takahashilabo/qr-tts-demo）では、デモ内に出典を明記しています。

---

## 付録: 試作の成果物マップ

| ファイル | 内容 |
|---|---|
| `demo-en.html` | 英語版デモ。QR 2枚分を埋め込み、モデル本来の声で再生＋WAV保存 |
| `demo.html` | 日本語版デモ。63枚分の復元＋SHA-256検証（読み上げは仮実装） |
| `qr/en-9k_1-of-1.png` | 英語・声モデルQR（1枚） |
| `qr/en-g2p_1-of-1.png` | 英語・発音規則QR（1枚） |
| `qr/ja-nano_01-of-63.png` 〜 `63-of-63.png` | 日本語モデルQR（63枚） |
| `README.md` / `README-en.md` | 実測値と検証記録 |
| `sample-en.wav` | 英語版の合成サンプル（24kHz） |

出典: https://github.com/Ampixa/sanoTTS ／ https://huggingface.co/ampixa/sanoTTS ／ https://ampixa.com/Q
