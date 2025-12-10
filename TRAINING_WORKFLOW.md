# Training Workflow: Visual Guide

## The Complete Pipeline

```
┌─────────────────────────────────────────────────────────────────────┐
│                         TRAINING PHASE                               │
│                     (Google Colab - 4-6 hours)                       │
└─────────────────────────────────────────────────────────────────────┘

    ┌──────────────────────┐         ┌──────────────────────┐
    │  KBLab Model         │         │  Mozilla Common      │
    │  kb-whisper-medium   │         │  Voice Swedish       │
    │                      │         │                      │
    │  Format: HuggingFace │         │  Format: Ready       │
    │  Size: ~1.5GB        │         │  Samples: 20k+       │
    └──────────┬───────────┘         └──────────┬───────────┘
               │                                 │
               │                                 │
               └────────────┬────────────────────┘
                            │
                            ▼
                ┌───────────────────────┐
                │   LoRA Fine-Tuning    │
                │                       │
                │  • Batch size: 8      │
                │  • Steps: 5000        │
                │  • Memory: 6-8GB      │
                │  • Time: 4-6 hours    │
                └───────────┬───────────┘
                            │
                            ▼
                ┌───────────────────────┐
                │  Trained Model        │
                │  (HuggingFace format) │
                │                       │
                │  ✓ Better accuracy    │
                │  ✓ Swedish optimized  │
                └───────────┬───────────┘
                            │
                            │
┌───────────────────────────┼───────────────────────────────────────┐
│                           │    CONVERSION PHASE                    │
│                           │    (5-10 minutes)                      │
└───────────────────────────┼───────────────────────────────────────┘
                            │
                            ▼
                ┌───────────────────────┐
                │  ct2-transformers-    │
                │  converter            │
                │                       │
                │  HuggingFace → CT2    │
                └───────────┬───────────┘
                            │
                            ▼
                ┌───────────────────────┐
                │  CTranslate2 Model    │
                │  (faster-whisper)     │
                │                       │
                │  ✓ 2-4x faster        │
                │  ✓ Lower memory       │
                │  ✓ Production ready   │
                └───────────┬───────────┘
                            │
                            │
┌───────────────────────────┼───────────────────────────────────────┐
│                           │    DEPLOYMENT PHASE                    │
│                           │    (WhisperLiveKit)                    │
└───────────────────────────┼───────────────────────────────────────┘
                            │
                            ▼
                ┌───────────────────────┐
                │  WhisperLiveKit       │
                │  Server               │
                │                       │
                │  --backend            │
                │    faster-whisper     │
                │  --model-path         │
                │    ./model-ct2        │
                │  --language sv        │
                └───────────┬───────────┘
                            │
                            ▼
                ┌───────────────────────┐
                │  Real-time Swedish    │
                │  Transcription        │
                │                       │
                │  ✓ Low latency        │
                │  ✓ High accuracy      │
                │  ✓ Your custom model  │
                └───────────────────────┘
```

## Format Compatibility Matrix

```
┌─────────────────────┬──────────────┬──────────────┬──────────────┐
│                     │  HuggingFace │  CTranslate2 │  WhisperLive │
│                     │  (PyTorch)   │  (CT2)       │  Kit         │
├─────────────────────┼──────────────┼──────────────┼──────────────┤
│ KBLab Model         │      ✅      │      ❌      │      ❌      │
│ (original)          │              │              │              │
├─────────────────────┼──────────────┼──────────────┼──────────────┤
│ Mozilla Common      │      ✅      │      ❌      │      ❌      │
│ Voice Dataset       │              │              │              │
├─────────────────────┼──────────────┼──────────────┼──────────────┤
│ LoRA Training       │      ✅      │      ❌      │      ❌      │
│                     │              │              │              │
├─────────────────────┼──────────────┼──────────────┼──────────────┤
│ Trained Model       │      ✅      │      ❌      │      ❌      │
│ (before conversion) │              │              │              │
├─────────────────────┼──────────────┼──────────────┼──────────────┤
│ Converted Model     │      ❌      │      ✅      │      ✅      │
│ (after conversion)  │              │              │              │
├─────────────────────┼──────────────┼──────────────┼──────────────┤
│ faster-whisper      │      ❌      │      ✅      │      ✅      │
│ backend             │              │              │              │
└─────────────────────┴──────────────┴──────────────┴──────────────┘
```

## Quick Commands Reference

### Training (Colab)
```python
# Load and train
model = WhisperForConditionalGeneration.from_pretrained("KBLab/kb-whisper-medium")
dataset = load_dataset("mozilla-foundation/common_voice_13_0", "sv-SE")
# ... train with LoRA ...
model.save_pretrained("./my-model")
```

### Conversion (Colab)
```bash
pip install ctranslate2
ct2-transformers-converter \
    --model ./my-model \
    --output_dir ./my-model-ct2 \
    --quantization float16
```

### Deployment (Local)
```bash
python -m whisperlivekit.basic_server \
    --backend faster-whisper \
    --model-path ./my-model-ct2 \
    --language sv
```

## File Sizes

```
Original KBLab Model (HF):        ~1.5 GB
After Training (HF):              ~1.5 GB (LoRA adds minimal size)
After Conversion (CT2 float16):   ~750 MB (50% smaller!)
After Conversion (CT2 int8):      ~400 MB (but slight quality loss)
```

## Time Estimates

```
┌────────────────────────┬──────────────┬─────────────┐
│ Phase                  │ Colab Free   │ Colab Pro   │
├────────────────────────┼──────────────┼─────────────┤
│ Setup & Download       │ 10-15 min    │ 5-10 min    │
│ Training (5000 steps)  │ 4-6 hours    │ 2-3 hours   │
│ Conversion to CT2      │ 5-10 min     │ 3-5 min     │
│ Download Model         │ 5-10 min     │ 2-5 min     │
├────────────────────────┼──────────────┼─────────────┤
│ TOTAL                  │ 5-7 hours    │ 2.5-4 hours │
└────────────────────────┴──────────────┴─────────────┘
```

## Memory Usage

```
┌────────────────────────┬──────────────┬─────────────┐
│ Phase                  │ GPU Memory   │ Fits Free?  │
├────────────────────────┼──────────────┼─────────────┤
│ Full Fine-tuning       │ 12-14 GB     │ ❌ Tight    │
│ LoRA Fine-tuning       │ 6-8 GB       │ ✅ Yes      │
│ Frozen Encoder         │ 8-10 GB      │ ✅ Yes      │
│ Conversion             │ 2-3 GB       │ ✅ Yes      │
│ Inference (CT2)        │ 1-2 GB       │ ✅ Yes      │
└────────────────────────┴──────────────┴─────────────┘
```

## Key Takeaways

1. **Training Format**: HuggingFace (PyTorch)
   - KBLab model: ✅ Ready
   - Mozilla dataset: ✅ Ready
   - No preprocessing needed

2. **Conversion Required**: HuggingFace → CTranslate2
   - Takes 5-10 minutes
   - Included in notebook
   - Mandatory for WhisperLiveKit

3. **Deployment Format**: CTranslate2
   - Used by faster-whisper
   - 2-4x faster inference
   - WhisperLiveKit compatible

4. **Memory**: LoRA makes it possible
   - Medium model: 6-8GB with LoRA
   - Fits in Colab free tier
   - No quality loss

## Next Steps

1. ✅ Upload notebook to Colab
2. ✅ Enable GPU (T4)
3. ✅ Run all cells (4-6 hours)
4. ✅ Download converted model
5. ✅ Use with WhisperLiveKit

**Everything is ready to go!** The dataset is compatible, the model is compatible, and the notebook handles all conversions automatically.
