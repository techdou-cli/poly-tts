# poly-tts — 多平台多后端语音合成 Skill

<!-- techdou-show:begin -->

[简体中文](README.md)

![poly-tts project illustration](.github/readme/techdou-show.webp)

<!-- techdou-show:end -->

Use one command-line interface to synthesize WAV audio with local Qwen3-TTS or CosyVoice3, or with the cloud-based DashScope service. Local backends can use an authorized reference recording and its verbatim transcript.

## Backends

| Backend | Environment | Voices and setup |
| --- | --- | --- |
| `qwen3tts` | Windows or Linux with an NVIDIA GPU | Voice cloning. Separate virtual environment and CUDA-enabled PyTorch, with a model of about 2.4 GB. Verified on Windows with an RTX 5070 Ti Laptop GPU with 12 GB VRAM. |
| `cosyvoice3` | Apple Silicon macOS (verified) or Linux | Voice cloning. Runs on CPU, uses its own virtual environment, and needs a model of about 9.1 GB. |
| `dashscope` | Cloud service using `qwen3-tts-flash` | Preset voices and a `DASHSCOPE_API_KEY`. No local model deployment required. |

An explicit `--backend` takes priority. Automatic routing uses the platform and configured backends. Windows prefers Qwen3-TTS, macOS prefers CosyVoice3, and DashScope can serve as a fallback. The local backends require incompatible Transformers versions, so the installer registers separate virtual environments in `~/.poly-tts/config.json`.

## Installation

Local backends require `uv` and `ffmpeg`. Models default to `~/.poly-tts/models/`. Choose one Qwen3-TTS install command. The first registers an existing model and the second downloads it from Hugging Face. Use `--download ms` for ModelScope. CosyVoice3 has a separate install command.

```bash
python scripts/install.py qwen3tts --model-dir "E:/models/Qwen3-TTS"
python scripts/install.py qwen3tts --download hf
python scripts/install.py cosyvoice3
python scripts/install.py doctor
python scripts/tts.py backends
```

DashScope reads its key from the environment. The Bash example below requires access to the service in the [Alibaba Cloud Model Studio console](https://bailian.console.aliyun.com). Replace the placeholder locally.

```bash
export DASHSCOPE_API_KEY="<your-api-key>"
```

## Usage

```bash
python scripts/tts.py "你好，世界。" -o out.wav
python scripts/tts.py "播报一段新闻" --backend dashscope --voice Cherry -o out.wav
python scripts/tts.py --text-file script.txt -o out.wav
```

A successful run prints `load=<s> gen=<s> dur=<s> rtf=<x>` + `OUTPUT=<path>`. Check that the output exists and is larger than the 44-byte WAV header. To inspect backend setup first, run `python scripts/tts.py backends`.

## Local voice bank

The local backends share `~/.poly-tts/voices/`. Provide a reference recording of 2.5–20 seconds, preferably 3–10 seconds, and a verbatim transcript. The examples register and reuse a voice, then show one-time synthesis from a reference.

```bash
python scripts/voice_manager.py add dou --wav rec.wav --text "参考音频逐字稿"
python scripts/tts.py "用我的声音说话" --voice dou -o me.wav
python scripts/tts.py "文本" -r ref.wav --reference-text "逐字稿" -o out.wav
```

Use either `--voice` or `--reference`. The `scripts/voice_manager.py` tool also supports `list`, `test`, `remove`, and `migrate`. Migration copies entries and leaves the old voice bank intact.

## Limits and data handling

- Clone only recordings authorized for voice cloning and the intended use.
- Local backends process input text and personal recordings on your machine. Qwen3-TTS may download an official demo reference on its first run if no custom reference is supplied.
- DashScope sends text to the cloud. Confirm that the text can be shared. It uses preset voices and splits long input into sentences before joining the audio.
- Local synthesis uses a single-instance lock. CosyVoice3 supports numeric speed and inline prosody tags. See [SKILL.md](SKILL.md) for backend-specific limits.

## Documentation, provenance, and license

- [Backend comparison and official sources](references/backends.md)
- [Verified macOS installation](references/deployment-macos.md) and [verified Windows installation](references/deployment-windows.md)
- [Agent entry point](SKILL.md)

This project grew out of [lhuaizhong](https://clawhub.ai/user/lhuaizhong)'s `cosyvoice3-macos` skill. Its current repository is [techdou/poly-tts](https://github.com/techdou/poly-tts). It retains the macOS CosyVoice3 setup and adds Qwen3-TTS and DashScope backends.

The skill code uses the [MIT license](LICENSE). The upstream [CosyVoice](https://github.com/QwenAudio/CosyVoice) and [Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS) models use Apache-2.0. [DashScope](https://help.aliyun.com/zh/model-studio/qwen-tts-api) is subject to Alibaba Cloud's service terms.
