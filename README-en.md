# QRコード英語TTS — sanoTTS 9k（QR 1枚）+ SGF3発音規則（QR 1枚）

日本語版試作（ja-nano 203KB → QR 63枚、読み上げは仮実装）の英語版作り直し。
英語はモデル自体が小さいので、**声モデルがQRコード1枚**に収まり、
**モデル本来の声**で読み上げられる。

## 結論・数値
- 声モデル: 8,979パラメータ + DSP位相80個。QRペイロード SNQ1 **2,795バイト**
  （2.49ビット/パラメータ、Version 40-L QR 1枚）。
  復元すると標準形 SNT1 18,342バイト（float16重み）。
- 発音規則（英文→音素）: SGF3 **2,795バイト**（546 rules + stress 32 + 例外190）。
  これもQR 1枚。espeak-ng WASM（約11.6MB）は不要。
- 合計 5,590バイト = QR 2枚で、任意の英文をモデル本来の声で読み上げ可能。
- 音質（公式・英語200文、Qwen3-ASR/UTMOS22）:
  QR版 WER **11.04%** / UTMOS **2.46**。16bit版（18.3KB）は WER 6.09% / 2.92、
  26k版（53.3KB）は 4.23% / 3.69、110k nano（203KB）は 3.89% / 4.19。
  粗いが聞き取れる水準。日本語版63枚との差は圧縮技術ではなくモデル規模
  （日本語11万 vs 英語9千パラメータ）。

## 検証（実施済み）
- 公式QR PNG（github.com/Ampixa/sanoTTS qr/sanotts_9k_qr.png と
  ampixa.com/Q の発音QR）を jsQR でデコード。
  SNQ1 SHA-256 `9159ef7b…70bbe`、SNT1 `cb102ca8…419c` は公式READMEと一致。
  SGF3 SHA-256 `208cbaaa…ca6c4`。
- QR PNGを segno で再生成（英数字セグメント + `#` のみバイトセグメント、
  Version 40-L）。jsQRで読み戻し、元ペイロード（4,214文字）と完全一致を確認。
- Nodeで合成: "Hello world. This voice fits inside a single QR code."
  → 音素65、92,416サンプル（3.85秒@24kHz）、peak 0.223、RMS 0.046。
- デモHTMLのスクリプトをDOMスタブでNode実行: 初期化でSHA-256照合一致、
  読み上げで4.53秒・peak 0.294・RMS 0.048の音声バッファ生成を確認。
  speechSynthesis は不使用。

## 成果物
- `demo-en.html` — 単一HTML（166KB）。ブラウザで開くだけ、オフライン可。
  QR 2枚の画像・ペイロード・ランタイム（snq1.js / sgf3.js / tiny_voice.js /
  nano_dsp.js 等）を埋め込み。英文入力→読み上げ、WAV保存付き。
- `qr/en-9k_1-of-1.png` — 声モデルQR（1枚、1480×1480）。
- `qr/en-g2p_1-of-1.png` — 発音規則QR（1枚）。
- `sample-en.wav` — Node合成サンプル（上記Hello world文、24kHz）。
- `work-en/` — 取得した公式コード・ペイロード・検証スクリプト・ビルドスクリプト。

## 正直な境界線
- QRに入っているのは重みと発音規則だけ。推論ランタイム（tiny_voice.js +
  nano_dsp.js、約90KBのJS）はQRの外で、このHTMLに埋め込んである。
  公式の「Honest boundary」と同じ。
- QRの実機スキャン（スマホカメラ）は未実施。Version 40-Lは非常に密。
  ただし jsQR によるPNGデコードと再生成QRの読み戻しは検証済み。
- 外部コードは実行前に中身を確認済み（fetchは未使用のロード関数のみ、
  eval・ネットワーク送信なし）。外部への送信・公開はしていない。
- ライセンス: sanoTTS はプロジェクト全体 GPL-3.0、推論ランタイムはMITと
  公式READMEに記載。デモ内に出典を明記。

## 出典
- https://github.com/Ampixa/sanoTTS （qr/README.md、qr/snq1.js、web/tiny_voice.js、web/nano_dsp.js）
- https://ampixa.com/Q （sgf3.js、発音規則QR）
