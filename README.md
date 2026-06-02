# faster-whisper-stt

Simple and fast Speech-to-Text (STT) powered by [faster-whisper](https://github.com/SYSTRAN/faster-whisper) — available as a standalone script **and** a FastAPI REST API.

---

## Features

- 🎙️ Transcribe audio files (.wav, .mp3, .m4a, .ogg, .flac, .webm)
- 🌍 Multi-language support (en, fr, de, es, it, pt, nl, ru, zh, ja, ko, ar, and more)
- ⚡ Realtime-speed transcription on CPU or GPU
- 🗂️ Per-segment and per-word timestamps (optional)
- 📡 REST API via FastAPI with auto-generated docs at `/docs`

---

## Setup

### 1. Create and activate a virtual environment

```bash
python -m venv stt-venv
source stt-venv/bin/activate        # Linux / macOS
# stt-venv\Scripts\activate         # Windows
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

---

## Usage

### Option A — Standalone script

Edit `stt.py` to set:
- your audio file path
- the target language (`language="en"` for English, `language="fr"` for French, etc.)
- the device (`cpu` or `cuda`)

Then run:

```bash
python stt.py
```

---

### Option B — FastAPI REST API

Start the server:

```bash
uvicorn api:app --reload --host 0.0.0.0 --port 8000
```

The API will be available at `http://localhost:8000`.  
Interactive docs (Swagger UI): `http://localhost:8000/docs`

#### Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | `/` | Health check |
| POST | `/transcribe` | Upload an audio file and get the transcription |

#### `/transcribe` parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `file` | file (form) | required | Audio file (.wav, .mp3, .m4a, .ogg, .flac, .webm) |
| `language` | string | `en` | Language code (e.g. `fr`, `de`, `es`) |
| `word_timestamps` | bool | `false` | Include per-word timestamps in the response |

#### Example with curl

```bash
curl -X POST "http://localhost:8000/transcribe" \
  -F "file=@/path/to/audio.wav" \
  -F "language=en"
```

#### Example response

```json
{
  "transcription": "The quick brown fox jumps over the lazy dog.",
  "language": "en",
  "language_probability": 0.9998,
  "duration_seconds": 0.312,
  "segments": [
    {
      "start": 0.0,
      "end": 3.42,
      "text": "The quick brown fox jumps over the lazy dog."
    }
  ]
}
```

---

## Model & Hardware

The default model is `tiny` (runs well on CPU). You can swap it for a larger model in `api.py` or `stt.py`:

| Model | Size | Speed | Accuracy |
|-------|------|-------|----------|
| tiny | ~75 MB | fastest | lowest |
| base | ~145 MB | fast | good |
| small | ~466 MB | medium | better |
| medium | ~1.5 GB | slow | great |
| large-v3 | ~3 GB | slowest | best |

To use GPU, change `device="cpu"` to `device="cuda"` in `api.py`.

---

## Project Structure

```
faster-whisper-stt/
├── api.py            # FastAPI application
├── stt.py            # Standalone transcription script
├── requirements.txt  # Python dependencies
└── README.md
```

---

## Sources

- [faster-whisper](https://github.com/SYSTRAN/faster-whisper)
- [openai/whisper-tiny on HuggingFace](https://huggingface.co/openai/whisper-tiny)
