# Gemini 2.5 Flash Native Audio Test

Test Google's **Gemini 2.5 Flash Native Audio** capabilities - real-time voice conversations with AI.

Based on Google's [December 2025 announcement](https://blog.google/products/gemini/gemini-audio-model-updates/) of improved voice AI features.

## Features

- Real-time voice conversation with Gemini
- 8 HD voice options (Puck, Charon, Kore, Fenrir, Aoede, Leda, Orus, Zephyr)
- Web UI with audio visualizer
- Python and JavaScript implementations
- Audio file analysis (transcription, description)

## Quick Start (Web UI)

```bash
# 1. Clone and start server
cd web
python3 -m http.server 8080

# 2. Open http://localhost:8080
# 3. Enter your API key (get one at https://aistudio.google.com/apikey)
# 4. Click "Start Conversation" and speak!
```

## Project Structure

```
gemini-native-audio-test/
├── web/
│   └── index.html          # Web UI for voice chat
├── python/
│   ├── requirements.txt
│   ├── audio_test.py       # Audio file analysis
│   └── live_audio.py       # CLI voice conversation
├── js/
│   ├── package.json
│   ├── audio_test.js       # Audio file analysis
│   └── live_audio.js       # Interactive test
├── .env.example            # API key template
└── test_setup.py           # Quick setup test
```

## Python Setup

```bash
cd python
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# For live audio (requires microphone)
sudo apt-get install portaudio19-dev  # Linux
pip install pyaudio

# Run
python live_audio.py
```

## JavaScript Setup

```bash
cd js
npm install
node audio_test.js path/to/audio.mp3
```

## API Key

Get your API key at [aistudio.google.com/apikey](https://aistudio.google.com/apikey)

Set it via:
- `.env` file: `GOOGLE_API_KEY=your-key`
- Environment: `export GOOGLE_API_KEY=your-key`
- Web UI: Enter directly in the input field

## Models Used

| Model | Use Case |
|-------|----------|
| `gemini-2.5-flash` | Standard audio understanding |
| `gemini-2.5-flash-native-audio-preview-12-2025` | Native audio (Live API) |

## Available Voices

| Voice | Style |
|-------|-------|
| Puck | Upbeat, energetic |
| Charon | Informative, clear |
| Kore | Firm, confident |
| Fenrir | Excitable, dynamic |
| Aoede | Breezy, natural |
| Leda | Youthful, energetic |
| Orus | Firm, decisive |
| Zephyr | Bright, cheerful |

## Key Improvements (Dec 2025)

- 71.5% function calling accuracy (ComplexFuncBench Audio)
- 90% instruction adherence (up from 84%)
- Improved multi-turn conversation quality
- Live speech translation (70+ languages)

## Resources

- [Google Blog - Gemini Audio Model Updates](https://blog.google/products/gemini/gemini-audio-model-updates/)
- [Live API Documentation](https://ai.google.dev/gemini-api/docs/live)
- [Live API Guide](https://ai.google.dev/gemini-api/docs/live-guide)

## License

MIT
