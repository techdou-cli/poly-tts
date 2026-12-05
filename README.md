# poly-tts — 多平台多后端语音合成 Skill

<!-- techdou-show:begin -->

[English](README.en.md)

![poly-tts 项目配图](.github/readme/techdou-show.webp)

<!-- techdou-show:end -->

通过同一个命令行入口，用本机 Qwen3-TTS、CosyVoice3 或云端 DashScope 把文字合成为 WAV。本地后端可使用已授权的参考录音和逐字稿。

## 后端矩阵

| 后端 | 环境 | 音色和安装 |
| --- | --- | --- |
| `qwen3tts` | Windows / Linux，NVIDIA GPU | 支持声音克隆。独立虚拟环境及 CUDA 版 PyTorch，模型约 2.4 GB。Windows 实测用 12 GB 显存的 RTX 5070 Ti Laptop。 |
| `cosyvoice3` | Apple Silicon macOS（实测）或 Linux | 支持声音克隆。CPU 可用，独立虚拟环境，模型约 9.1 GB。 |
| `dashscope` | 云端，使用 `qwen3-tts-flash` | 使用预置音色，需要 `DASHSCOPE_API_KEY`。本机无需部署模型。 |

显式指定的 `--backend` 优先。自动路由依据平台与已配置的可用后端。Windows 优先 Qwen3-TTS，macOS 优先 CosyVoice3，DashScope 可作后备。两套本地后端的 Transformers 版本不兼容，应分别使用安装器登记在 `~/.poly-tts/config.json` 的虚拟环境。

## 安装

本地后端需要 `uv` 和 `ffmpeg`。模型默认放在 `~/.poly-tts/models/`。Qwen3-TTS 的两条安装命令选一条，第一条登记已有模型，第二条从 Hugging Face 下载，ModelScope 对应 `--download ms`。CosyVoice3 使用独立安装命令。

```bash
python scripts/install.py qwen3tts --model-dir "E:/models/Qwen3-TTS"
python scripts/install.py qwen3tts --download hf
python scripts/install.py cosyvoice3
python scripts/install.py doctor
python scripts/tts.py backends
```

DashScope 从环境变量读取密钥。下例为 Bash，需先在[阿里云百炼](https://bailian.console.aliyun.com)开通相应服务。将占位符替换为本机使用的密钥。

```bash
export DASHSCOPE_API_KEY="<your-api-key>"
```

## 使用

```bash
python scripts/tts.py "你好，世界。" -o out.wav
python scripts/tts.py "播报一段新闻" --backend dashscope --voice Cherry -o out.wav
python scripts/tts.py --text-file script.txt -o out.wav
```

成功输出包含 `load=<s> gen=<s> dur=<s> rtf=<x>` + `OUTPUT=<path>`。确认文件存在且大于 WAV 文件头的 44 字节。测试已有后端时，Agent 可先运行 `python scripts/tts.py backends` 查看配置状态。

## 本地音色库

本地后端共用 `~/.poly-tts/voices/`。参考音频时长为 2.5–20 秒，推荐 3–10 秒，并附逐字稿。下面依次演示注册音色、使用已注册音色和一次性使用参考音频。

```bash
python scripts/voice_manager.py add dou --wav rec.wav --text "参考音频逐字稿"
python scripts/tts.py "用我的声音说话" --voice dou -o me.wav
python scripts/tts.py "文本" -r ref.wav --reference-text "逐字稿" -o out.wav
```

`--voice` 和 `--reference` 二选一。`scripts/voice_manager.py` 也支持 `list`、`test`、`remove` 和 `migrate`，迁移会复制旧记录并保留源库。

## 限制和数据流向

- 只克隆经过授权的录音。授权范围应覆盖声音克隆及拟用于的场景。
- 本地后端在本机处理待合成文本和个人参考录音。Qwen3-TTS 无指定参考音色时，可能首次联网下载官方示例。
- DashScope 会上传文本，使用前确认允许发送。它使用预置音色，长文本会按句分段再拼接。
- 本地合成使用单实例锁。CosyVoice3 支持数值语速和行内韵律标签。各后端的具体区别见 [SKILL.md](SKILL.md)。

## 文档、来源与许可

- [后端对比与官方来源](references/backends.md)
- [macOS 实测部署](references/deployment-macos.md)与 [Windows 实测部署](references/deployment-windows.md)
- [Agent 入口](SKILL.md)

本项目由 [lhuaizhong](https://clawhub.ai/user/lhuaizhong) 的 `cosyvoice3-macos` 技能演进而来。现有仓库为 [techdou/poly-tts](https://github.com/techdou/poly-tts)，保留 macOS CosyVoice3 路径，增加 Qwen3-TTS 与 DashScope 后端。

技能代码采用 [MIT](LICENSE)。上游 [CosyVoice](https://github.com/QwenAudio/CosyVoice) 和 [Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS) 模型采用 Apache-2.0。[DashScope](https://help.aliyun.com/zh/model-studio/qwen-tts-api) 按阿里云服务条款使用。
