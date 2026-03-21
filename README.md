# NimbleType

A local, offline speech-to-text tool for Windows — speaks to your cursor, in any application, no cloud required.

---

## Which download do I need?

| File | For whom? |
|------|-----------|
| `NimbleType-vX.X.X-windows-cuda.zip` | **NVIDIA GPU** (RTX / GTX) — best performance |
| `NimbleType-vX.X.X-windows-vulkan.zip` | **AMD / Intel / NVIDIA** — universal GPU acceleration |
| `NimbleType-vX.X.X-windows-cpu.zip` | **No GPU required** — runs on any Windows PC |

> Not sure? Pick the **CPU** build — it works everywhere.

---

## Quick start

1. Download and extract the ZIP for your hardware
2. Run `NimbleType.exe` — a tray icon appears in the taskbar
3. **Right-click the tray icon → Settings**
4. In the Settings window, go to the **Model** section and download a model (see below)
5. Click **Save & Restart**, then click into any application and press the hotkey

> **Default hotkey:** `Ctrl+W` — press once to start recording, press again to stop.

---

## Models

Models are downloaded directly from the Settings window (**right-click tray icon → Settings → Model section**). No manual download needed.

| Model | Size | Quality | GPU needed? | Notes |
|-------|------|---------|-------------|-------|
| `ggml-tiny.bin` | 75 MB | Basic | No | Set language manually for best results |
| `ggml-base.bin` | 142 MB | Good | No | Recommended starting point |
| `ggml-small.bin` | 466 MB | Better | No | Set language manually for best results |
| `ggml-medium.bin` | 1.5 GB | Great | Recommended | Supports auto language detection |
| `ggml-large-v3.bin` | 3.1 GB | Best | Required | Supports auto language detection |

**Recommendation:** Start with `ggml-base.bin`. If accuracy is not sufficient, try `ggml-small.bin` or `ggml-medium.bin`.

> **Tip:** For tiny / base / small models, set the language explicitly in Settings instead of leaving it on *Auto* — this noticeably improves accuracy.

---

## System requirements

| | Minimum |
|-|---------|
| **Windows** | 10 64-bit (Windows 11 recommended) |
| **RAM** | 4 GB (8 GB+ for medium / large models) |
| **GPU** | Optional — NVIDIA for CUDA build, any GPU for Vulkan build |
| **Disk** | 500 MB + model size |

---

## How to use

### Toggle mode (default)
Press the hotkey once → recording starts.  
After each natural speech pause, the transcribed text is automatically typed at your cursor.  
Press the hotkey again to stop.

### Push-to-Talk mode
Hold the hotkey while speaking → release to transcribe and insert the text.

Switch between modes in **Settings → Recording → Activation mode**.

> **Note:** After changing any setting, click **Save & Restart** — the app restarts automatically and applies the new configuration.

---

## Troubleshooting

**No text appears after speaking**
- Check that a model is downloaded (Settings → Model section)
- Make sure the correct microphone is selected (Settings → Recording → Microphone)
- Try a different activation mode (Toggle vs Push-to-Talk)
- Check `logs/app.log` next to the `.exe` for error details

**Poor transcription accuracy**
- Set the language explicitly in Settings instead of *Auto* (especially for tiny/base/small models)
- Try a larger model (base → small → medium)
- Speak clearly and close to the microphone

**App does not start / tray icon missing**
- Make sure you extracted the full ZIP — do not run directly from inside the archive
- Check that `NimbleType.exe` is in the same folder as `WebView2Loader.dll` and the `ui/` folder

**CUDA build: no GPU acceleration**
- Confirm you have an NVIDIA GPU and up-to-date drivers
- The app automatically falls back to CPU if CUDA is unavailable

---

## License

MIT — see [LICENSE](LICENSE).

Third-party library licenses are included in `THIRD_PARTY_LICENSES.txt` inside the ZIP.

NimbleType is not affiliated with or endorsed by OpenAI.  
Whisper model weights are subject to the [OpenAI model license](https://github.com/openai/whisper/blob/main/LICENSE).
