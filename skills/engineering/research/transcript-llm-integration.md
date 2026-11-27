# Transcript LLM Integration Research (Updated)

## Overview

Research report on local speech-to-text engines that could be integrated into the `yt-transcript` skill to provide transcription capabilities beyond YouTube's built-in captions.

## Key Correction

The previous research recommended SenseVoice-Small and Distil-Whisper-large-v3.5 as standalone models. This was incorrect: those are **model names**, not application names. They require a runtime (transcribe.cpp, faster-whisper, whisper.cpp) to execute. The user prefers **Faster-Whisper-XXL** (Purfview/whisper-standalone-win), a standalone Windows executable that bundles ffmpeg and all Python dependencies.

## Recommended Engine: Faster-Whisper-XXL

### What it is
- Standalone executable (`faster-whisper-xxl.exe`) from Purfview/whisper-standalone-win
- Packages faster-whisper + CTranslate2 + ffmpeg into a single self-contained binary
- No Python installation required (all dependencies embedded in `_xxl_data/`)
- Auto-downloads CTranslate2 models from HuggingFace
- GPU auto-detection (CUDA if available, else CPU)
- Handles long audio natively (no 30-second cap, unlike SenseVoice-Small direct inference)
- Multilingual (99+ languages)
- VAD built-in (voice activity detection, default: silero_v4_fw)
- Output formats: json, lrc, txt, text, vtt, srt, tsv, all

### Download
- Release: r245.4 (2025-04-13)
- Windows 7z: `Faster-Whisper-XXL_r245.4_windows.7z` (1.33 GB)
- URL: https://github.com/Purfview/whisper-standalone-win/releases/download/Faster-Whisper-XXL/Faster-Whisper-XXL_r245.4_windows.7z
- Extracted size: ~4.3 GB (includes Python runtime + CUDA libs + ffmpeg)

### Local installation
- Path: `E:/GPT/transcribe/Faster-Whisper-XXL/`
- Binary: `faster-whisper-xxl.exe` (40 MB)
- ffmpeg: `ffmpeg.exe` (82 MB, bundled)
- Python runtime: `_xxl_data/` (4.3 GB, embedded)
- Models: `_models/` (CTranslate2 format, auto-downloaded)
- Available models: faster-whisper-small, faster-whisper-distil-large-v2, faster-distil-whisper-large-v2, faster-distil-whisper-large-v3

### Key CLI options
| Option | Description | Default |
|--------|-------------|---------|
| `--model` / `-m` | Model name (tiny, base, small, medium, large-v3, distil-large-v3, etc.) | medium |
| `--model_dir` | Path to store model files | `_models` next to exe |
| `--output_dir` / `-o` | Output directory | source file location |
| `--output_format` / `-f` | Output format(s): json, lrc, txt, text, vtt, srt, tsv, all | srt |
| `--language` / `-l` | Language (auto-detect if None) | None |
| `--device` / `-d` | cuda or cpu (auto-detect) | cuda if available |
| `--compute_type` / `-ct` | Quantization: auto, int8, float16, float32, etc. | auto |
| `--vad_filter` / `-vad` | Voice activity detection | True |
| `--sentence` | Split lines to sentences | False |
| `--threads` | CPU threads | 0 (auto) |
| `--task` | transcribe or translate | transcribe |
| `--word_timestamps` / `-wt` | Word-level timestamps | True |
| `--hotwords` | Hint words/phrases | None |
| `--initial_prompt` / `-prompt` | Context prompt | auto |
| `--batched` | Batched inference (faster, lower quality) | False |
| `--beep_off` | Disable completion beep | False |
| `--print_progress` / `-pp` | Print progress bar | False |
| `--postfix` | Add language as filename postfix | False |
| `--skip` | Skip if subtitle exists | False |

### Model storage
- User preference: `%USERPROFILE%/.config/yt-transcript/models/`
- Faster-Whisper-XXL auto-downloads CTranslate2 models into `--model_dir`
- Model "small": ~483 MB (CTranslate2 format, as seen in `_models/faster-whisper-small/`)
- Model "small.en": English-only, slightly better accuracy
- Model names accepted: tiny, tiny.en, base, base.en, small, small.en, medium, medium.en, large-v2, large-v3, distil-large-v2, distil-large-v3, distil-large-v3.5, turbo

### Output format mapping
| Format | Description | Use case |
|--------|-------------|----------|
| vtt | WebVTT subtitle | Timestamped subtitles |
| text | Plain text (no timestamps) | Transcript for reading |
| txt | Text with timestamps | Transcript with timing |
| srt | SubRip subtitle | Standard subtitle format |
| json | JSON with segments | Programmatic access |
| all | All formats | Maximum compatibility |

### Recommended invocation for yt-transcript
```bash
faster-whisper-xxl.exe "<audio_file>" \
  --model small \
  --model_dir "%USERPROFILE%/.config/yt-transcript/models/" \
  --output_dir "<tmp_or_output_dir>" \
  --output_format vtt,text,txt \
  --sentence \
  --language None \
  --device auto \
  --compute_type auto \
  --vad_filter True \
  --beep_off
```

### Notes
- `--language None` enables auto-detection (like faster-whisper's `info.language`)
- `--sentence` requires `--language` to be specified for best results; with auto-detect, it may not work optimally
- `--model_dir` must point to the models folder; the binary auto-downloads if the model is missing
- The binary includes ffmpeg, so no separate ffmpeg installation is needed
- GPU auto-detection: uses CUDA if available, falls back to CPU
- VAD is enabled by default (silero_v4_fw), filters out non-speech segments
- Long audio is handled natively via Whisper's sliding window / chunked algorithms

### Caveats
- The standalone package is large (~1.33 GB download, ~4.3 GB extracted) due to embedded Python runtime + CUDA libs
- No official license stated in the repository
- The binary is Windows-only (Linux version also available as separate release)
- Model download happens on first use; requires internet access
- `--sentence` "Doesn't work well when --language is not specified" (from help text)

### Model storage location
- User preference: `%USERPROFILE%/.config/yt-transcript/models/`
- This aligns with the existing config directory used by ytt.js (`~/.config/yt-transcript/`)
- Models are CTranslate2 format (model.bin, config.json, tokenizer.json, vocabulary.txt)
- The `ggml-small.bin` command from ggerganov/whisper.cpp is for **whisper.cpp format**, NOT Faster-Whisper-XXL format. Faster-Whisper-XXL auto-downloads CTranslate2 models. No manual model download is needed.

### Binary distribution
- The standalone 7z archive contains: faster-whisper-xxl.exe, ffmpeg.exe, _xxl_data/ (Python runtime), _models/ (optional pre-downloaded models)
- For "least dependencies": bundle the binary in the skill's `bin/` folder (gitignored) or require it on PATH
- Auto-download: extract 7z on first call, or require user to install manually
- The binary is self-contained; no external Python installation needed

### Comparison with previous recommendations
| Aspect | SenseVoice-Small | Distil-Whisper (transcribe.cpp) | Faster-Whisper-XXL |
|--------|-----------------|--------------------------------|-------------------|
| Type | Model + runtime | Model + runtime | Standalone application |
| Model size | 234M (253 MB Q8_0) | 756M (~1.5 GB) | small: 244M (~483 MB CTranslate2) |
| Long audio | 30s cap (unacceptable) | Unlimited (Whisper long-form) | Unlimited (Whisper long-form) |
| Languages | 5 (zh/yue/en/ja/ko) | English only | 99+ |
| VTT output | No | No | Yes |
| VAD | Separate model needed | Separate model needed | Built-in |
| GPU | Via runtime | Via runtime | Auto-detect |
| ffmpeg | External | External | Bundled |
| Dependencies | Runtime + model | Runtime + model | None (self-contained) |
| License | FunASR MODEL_LICENSE | MIT | Not stated |