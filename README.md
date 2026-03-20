# NimbleType

Lokal laufendes Spracherkennungs-Tool für Windows — tippe diktierte Sprache direkt an die Cursorposition, in jeder Anwendung, ohne Cloud.

Powered by [whisper.cpp](https://github.com/ggml-org/whisper.cpp) · MIT License

---

## Welche Variante herunterladen?

| Datei | Für wen? |
|-------|----------|
| `NimbleType-vX.X.X-windows-cuda.zip` | **NVIDIA-GPU** (RTX/GTX) — beste Performance |
| `NimbleType-vX.X.X-windows-vulkan.zip` | **AMD / Intel / NVIDIA** — universell, GPU-beschleunigt |
| `NimbleType-vX.X.X-windows-cpu.zip` | **Kein GPU nötig** — läuft auf jedem Windows-PC |

> Unsicher? Nimm die **CPU**-Variante — sie funktioniert überall.

---

## Installation

1. ZIP herunterladen und entpacken
2. Eine Whisper-Modelldatei in den `models/`-Ordner legen (siehe unten)
3. `NimbleType.exe` starten — ein Tray-Icon erscheint in der Taskleiste
4. Rechtsklick auf das Tray-Icon → **Einstellungen**, um Modell, Mikrofon, Sprache und Hotkey zu konfigurieren

---

## Modelle herunterladen

Modelle können direkt über die Einstellungen heruntergeladen werden (Rechtsklick → Einstellungen → Modelle), oder manuell:

| Modell | Größe | Qualität | GPU nötig? |
|--------|-------|----------|------------|
| `ggml-tiny.bin` | 75 MB | Basis | Nein |
| `ggml-base.bin` | 142 MB | Gut | Nein |
| `ggml-small.bin` | 466 MB | Besser | Nein |
| `ggml-medium.bin` | 1,5 GB | Super | Empfohlen |
| `ggml-large-v3.bin` | 3,1 GB | Beste Qualität | Ja |

**Manuell (PowerShell):**
```powershell
Invoke-WebRequest `
  -Uri "https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-base.bin" `
  -OutFile "models\ggml-base.bin"
```

Die Datei in den `models/`-Ordner neben die `NimbleType.exe` legen.

---

## Systemanforderungen

| | Minimum |
|--|---------|
| **Windows** | 10 64-Bit (Windows 11 empfohlen) |
| **RAM** | 4 GB (8 GB+ für medium/large) |
| **GPU** | Optional — NVIDIA für CUDA, beliebig für Vulkan |

---

## Bedienung

- **Toggle-Modus** (Standard): Hotkey einmal drücken → Aufnahme startet; Text wird nach jeder Sprechpause automatisch an den Cursor gesendet. Hotkey erneut drücken → Stop.
- **Push-to-Talk**: Taste gedrückt halten → sprechen → loslassen → Text wird eingefügt.

Hotkey und Modus sind in den Einstellungen (Rechtsklick → Einstellungen) konfigurierbar.

---

## Lizenz

MIT — siehe [LICENSE](LICENSE).

Die enthaltenen Drittbibliotheken und deren Lizenztexte sind in der jeweiligen ZIP-Datei unter `THIRD_PARTY_LICENSES.txt` aufgeführt.

NimbleType ist nicht mit OpenAI verbunden oder von OpenAI autorisiert.  
Die Whisper-Modellgewichte unterliegen der [OpenAI Model License](https://github.com/openai/whisper/blob/main/LICENSE).
