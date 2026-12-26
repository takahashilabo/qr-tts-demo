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

[ステップバイステップガイド](GUIDE.md)
