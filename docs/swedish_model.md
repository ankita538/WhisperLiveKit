# Swedish Language Fine-Tuned Model Support

## Overview

WhisperLiveKit now includes automatic support for a fine-tuned Swedish Whisper model to improve transcription quality for Swedish language audio.

## Fine-Tuned Model

When Swedish language is selected, the system automatically uses:
- **Model**: `KBLab/kb-whisper-medium`
- **Source**: [KBLab (Royal Swedish Library)](https://huggingface.co/KBLab/kb-whisper-medium)
- **Backend**: Faster-Whisper (automatically selected)

This fine-tuned model provides significantly better transcription accuracy for Swedish compared to the standard Whisper models.

## Usage

### Command Line

Simply specify Swedish language when starting the server:

```bash
# Using language code (automatic fine-tuned model)
wlk --model base --language sv

# Or explicitly specify the model path
python -m whisperlivekit.basic_server --backend faster-whisper --model-path KBLab/kb-whisper-medium --language sv

# The fine-tuned model will be automatically used
# You'll see: "Swedish language detected. Using fine-tuned model: KBLab/kb-whisper-medium"
```

### Web Interface

1. Start the server with any model:
   ```bash
   wlk --model base
   ```

2. Open your browser to `http://localhost:8000`

3. Select "Swedish" from the language dropdown

4. The backend will automatically use the fine-tuned Swedish model

### Python API

```python
from whisperlivekit import TranscriptionEngine, AudioProcessor

# Initialize with Swedish language
engine = TranscriptionEngine(
    lan='sv',  # or 'swedish'
    backend='faster-whisper',
    backend_policy='simulstreaming'
)

# The fine-tuned model will be automatically loaded
processor = AudioProcessor(transcription_engine=engine, lan='sv')
```

## How It Works

The system automatically detects when Swedish language (`sv` or `swedish`) is selected and:

1. **Checks for custom model**: If you haven't specified a custom `--model-path`, it proceeds to step 2
2. **Loads fine-tuned model**: Automatically sets `model_path` to `KBLab/kb-whisper-medium`
3. **Selects optimal backend**: Automatically uses `faster-whisper` backend for best performance
4. **Downloads on first use**: The model is downloaded from Hugging Face on first use and cached locally

## Override Behavior

If you want to use a different model for Swedish, you can override the automatic selection:

```bash
# Use standard Whisper model instead of fine-tuned
wlk --language sv --model large-v3

# Use your own custom model
wlk --language sv --model-path /path/to/your/model
```

## Backend Policies

The Swedish fine-tuned model works with both streaming policies:

- **SimulStreaming** (default): Ultra-low latency with AlignAtt policy
- **LocalAgreement**: Alternative streaming policy

```bash
# SimulStreaming (default)
wlk --language sv --backend-policy simulstreaming

# LocalAgreement
wlk --language sv --backend-policy localagreement
```

## Requirements

The fine-tuned Swedish model requires:
- `faster-whisper` package (automatically installed with WhisperLiveKit)
- Internet connection for first-time model download
- Sufficient disk space for model cache (~1.5GB)

## Performance

The fine-tuned model provides:
- **Better accuracy** for Swedish-specific phonetics and vocabulary
- **Improved handling** of Swedish names, places, and terminology
- **Same latency** as standard Whisper models
- **Compatible** with all WhisperLiveKit features (diarization, translation, etc.)

## Other Languages

For other languages, WhisperLiveKit continues to use the standard Whisper models. The workflow remains unchanged:

```bash
# English - uses standard model
wlk --language en --model base

# French - uses standard model
wlk --language fr --model medium
```

## Troubleshooting

### Model Download Issues

If the model fails to download:
```bash
# Pre-download the model using faster-whisper
python -c "from faster_whisper import WhisperModel; WhisperModel('KBLab/kb-whisper-medium')"
```

### Memory Issues

If you encounter memory issues with the medium-sized model:
```bash
# Use a smaller standard model instead
wlk --language sv --model small
```

### Backend Issues

If faster-whisper is not available:
```bash
# Install faster-whisper
pip install faster-whisper
```

## Contributing

To add support for other fine-tuned models:
1. Edit `whisperlivekit/simul_whisper/backend.py`
2. Edit `whisperlivekit/local_agreement/whisper_online.py`
3. Add language detection logic similar to Swedish implementation
4. Submit a pull request with documentation
