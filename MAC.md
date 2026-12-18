# Koeiro on macOS (Apple Silicon・実験的)

CPU のみで動かす手順です。この対応の作者は Mac 実機で確認していません。
[PR #4](https://github.com/heynegix/koeiro/pull/4) では利用者から、Mac mini (M4) で AI声変換と BlackHole 経由の出力まで、
M1 MacBook（利用者のフォーク）でモニターまで動いたと報告されています。以降の変更は実機で未確認です。

## 動作環境

- macOS 14+ / Apple Silicon（M1/M2/M3/M4）。Intel Mac は固定版の torch 2.5.1 に wheel がないため AI 環境を作れません
- Python 3.12 系
- CPU 推論のみ（CUDA/MPS は未使用）
- 音声は Core Audio（PortAudio）経由

## セットアップ

```bash
git clone https://github.com/heynegix/koeiro.git
cd koeiro
xcode-select --install        # git と clang++（未導入の場合）
brew install python@3.12 portaudio ffmpeg uv
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python3.12 tools/setup_release.py
.venv/bin/python app.py
```

`tools/setup_release.py` は macOS では torch を通常の PyPI から入れ（固定版の `+cpu` は外します）、Female DSP もビルドします。

## 音声ルーティング

- 入力：マイク（Core Audio）
- 出力：BlackHole 等の仮想デバイス（例：`BlackHole 2ch`）
- モニター：ヘッドホン（出力専用ストリーム）
- 入力と出力は同じホスト API（Core Audio）にしてください。
- 48 kHz / 256 frames が安定です。

## Female DSP（ネイティブ）

セットアップで自動的にビルドします。手動で作り直す場合：

```bash
# Apple Silicon の場合
python3 tools/build_native.py --platform mac-arm64
# Intel Mac の場合
python3 tools/build_native.py --platform mac-x64
```

生成物は `src/processors/native/female_dsp_arm64.dylib`（+ `.json`）です。
C++ 側は Windows の `__declspec` / SSE を macOS で無効化してあり、ARM64 では no-op の浮動小数モードで動きます。

## 制限事項

- GPU 推論なし（CPU のみ）。MPS 対応は今後の課題です。
- frozen バンドル／自動アップデートなし。ソース実行のみです。
  - `pick_asset(..., platform="mac", kind="frozen")` は `None` を返します。
- 設定は `~/Library/Application Support/Koeiro/`（frozen 時）です。
- BlackHole は別途インストールしてください。

## トラブルシュート

- `PortAudio` がない：`brew install portaudio` 後に `.venv` を作り直してください。
- デバイスが出ない：`--list-devices` で Core Audio の名前を確認してください。
- 音が途切れる：入出力を同じ 48 kHz、バッファ 256 にそろえてください。
- モニターを入力と同じ機器にすると入力が止まる：Audio MIDI 設定でその機器を 48 kHz にしてください（サンプルレートが違うと止まるとの利用者報告があります）。
