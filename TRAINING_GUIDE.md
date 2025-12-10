# Swedish Model Training Guide

## Quick Answer to Your Questions

### Will it run on faster-whisper backend?
**YES** - After conversion. The workflow is:
1. Train in HuggingFace format (PyTorch)
2. Convert to CTranslate2 format
3. Use with faster-whisper backend in WhisperLiveKit

### Is the dataset ready to train KBLab model?
**YES** - Mozilla Common Voice Swedish dataset is perfectly formatted and ready to use with the KBLab model.

---

## Understanding the Formats

### 1. Training Format: HuggingFace Transformers (PyTorch)

**What it is:**
- Standard PyTorch model format
- Used by Hugging Face ecosystem
- Required for training/fine-tuning

**Where it's used:**
- KBLab/kb-whisper-medium (source model)
- Training with Mozilla Common Voice
- LoRA fine-tuning

**File structure:**
```
model/
├── config.json
├── pytorch_model.bin (or model.safetensors)
├── tokenizer.json
└── preprocessor_config.json
```

### 2. Inference Format: CTranslate2 (faster-whisper)

**What it is:**
- Optimized format for fast inference
- Used by faster-whisper library
- 2-4x faster than PyTorch

**Where it's used:**
- WhisperLiveKit's faster-whisper backend
- Production deployment
- Real-time transcription

**File structure:**
```
model/
├── config.json
├── model.bin
├── tokenizer.json
└── vocabulary.txt
```

---

## Complete Training Workflow

### Step 1: Train with HuggingFace Format

```python
# Load KBLab model (HuggingFace format)
from transformers import WhisperForConditionalGeneration
model = WhisperForConditionalGeneration.from_pretrained("KBLab/kb-whisper-medium")

# Load Mozilla Common Voice (already formatted)
from datasets import load_dataset
dataset = load_dataset("mozilla-foundation/common_voice_13_0", "sv-SE")

# Train with LoRA
# ... (see notebook)
```

**Why this format?**
- All training libraries use PyTorch
- Mozilla Common Voice is pre-formatted for HuggingFace
- LoRA/PEFT only works with HuggingFace models

### Step 2: Convert to CTranslate2

```bash
# After training, convert to faster-whisper format
ct2-transformers-converter \
    --model ./trained-model \
    --output_dir ./trained-model-ct2 \
    --quantization float16
```

**Why convert?**
- WhisperLiveKit uses faster-whisper backend
- 2-4x faster inference
- Lower memory usage
- Better for real-time streaming

### Step 3: Use with WhisperLiveKit

```bash
# Use the converted model
python -m whisperlivekit.basic_server \
    --backend faster-whisper \
    --model-path ./trained-model-ct2 \
    --language sv
```

---

## Dataset Compatibility

### Mozilla Common Voice Swedish

**Status:** ✅ **Fully Ready**

**What's included:**
- ~20,000+ validated Swedish audio clips
- Transcriptions in Swedish
- Pre-formatted for HuggingFace
- Automatic audio resampling to 16kHz

**How to use:**
```python
from datasets import load_dataset, Audio

# Load Swedish dataset
dataset = load_dataset("mozilla-foundation/common_voice_13_0", "sv-SE")

# Cast to correct audio format (automatic)
dataset = dataset.cast_column("audio", Audio(sampling_rate=16000))

# Ready to train!
```

**No preprocessing needed:**
- Audio is automatically resampled
- Text is already cleaned
- Train/test splits are provided
- Works directly with Whisper models

---

## KBLab Model Compatibility

### KBLab/kb-whisper-medium

**Current format:** HuggingFace Transformers ✅
**Training compatible:** YES ✅
**Dataset compatible:** YES ✅
**Faster-whisper compatible:** After conversion ✅

**What you need to know:**
1. KBLab model is in HuggingFace format (perfect for training)
2. Mozilla Common Voice works directly with it
3. After training, convert to CTranslate2 for faster-whisper
4. WhisperLiveKit will use the converted model

---

## Format Conversion Details

### Why Two Formats?

**Training (HuggingFace):**
- ✅ Full model access for fine-tuning
- ✅ LoRA/PEFT support
- ✅ All training libraries compatible
- ❌ Slower inference
- ❌ Higher memory usage

**Inference (CTranslate2):**
- ✅ 2-4x faster inference
- ✅ Lower memory usage
- ✅ Optimized for production
- ❌ Cannot be trained directly
- ❌ Requires conversion from HuggingFace

### Conversion Command Explained

```bash
ct2-transformers-converter \
    --model ./trained-model \              # Input: HuggingFace model
    --output_dir ./trained-model-ct2 \     # Output: CTranslate2 model
    --quantization float16                 # Reduce size, maintain quality
```

**Quantization options:**
- `float32`: Full precision (largest, slowest)
- `float16`: Half precision (recommended, 2x smaller)
- `int8`: 8-bit quantization (4x smaller, slight quality loss)

---

## Complete Example: End-to-End

### 1. Train on Colab

```python
# In Colab notebook
from transformers import WhisperForConditionalGeneration
from datasets import load_dataset

# Load base model (HuggingFace format)
model = WhisperForConditionalGeneration.from_pretrained("KBLab/kb-whisper-medium")

# Load dataset (ready to use)
dataset = load_dataset("mozilla-foundation/common_voice_13_0", "sv-SE")

# Train with LoRA
# ... (4-6 hours)

# Save trained model
model.save_pretrained("./my-swedish-model")
```

### 2. Convert to CTranslate2

```bash
# In Colab
!pip install ctranslate2
!ct2-transformers-converter \
    --model ./my-swedish-model \
    --output_dir ./my-swedish-model-ct2 \
    --quantization float16

# Download the ct2 model
!zip -r my-swedish-model-ct2.zip ./my-swedish-model-ct2
```

### 3. Use Locally with WhisperLiveKit

```bash
# Extract the downloaded zip
unzip my-swedish-model-ct2.zip

# Run WhisperLiveKit with your model
python -m whisperlivekit.basic_server \
    --backend faster-whisper \
    --model-path ./my-swedish-model-ct2 \
    --language sv
```

---

## Troubleshooting

### "Model format not compatible with faster-whisper"

**Problem:** Trying to use HuggingFace model directly with faster-whisper

**Solution:** Convert to CTranslate2 first
```bash
ct2-transformers-converter --model ./model --output_dir ./model-ct2
```

### "Dataset not found or incompatible"

**Problem:** Dataset loading issues

**Solution:** Mozilla Common Voice is ready to use:
```python
from datasets import load_dataset
dataset = load_dataset("mozilla-foundation/common_voice_13_0", "sv-SE")
# No preprocessing needed!
```

### "Out of memory during training"

**Problem:** Model too large for GPU

**Solution:** Use LoRA (already in notebook)
```python
from peft import LoraConfig, get_peft_model
# Reduces memory from 14GB to 6-8GB
```

---

## Summary

| Aspect | Status | Notes |
|--------|--------|-------|
| KBLab model format | ✅ HuggingFace | Perfect for training |
| Mozilla dataset | ✅ Ready | No preprocessing needed |
| Training on Colab | ✅ Possible | Use LoRA for medium model |
| Faster-whisper use | ✅ After conversion | Convert to CTranslate2 |
| WhisperLiveKit compatible | ✅ Yes | Use converted model |

**Bottom line:** Everything is ready to go! Just follow the notebook, convert the model, and use it with WhisperLiveKit.
