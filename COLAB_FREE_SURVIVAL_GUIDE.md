# Colab Free Survival Guide: Training Despite Shutdowns

## 🚨 The Problem

**Colab Free Limitations:**
- **Max session time**: 12 hours
- **Idle timeout**: 90 minutes (if no activity)
- **Random disconnections**: Can happen anytime
- **GPU not guaranteed**: Sometimes no GPU available

**Training time needed**: 6-8 hours for medium model

## ✅ Solutions & Strategies

---

## Strategy 1: Checkpoint Saving (MOST IMPORTANT)

### The notebook already includes this:

```python
training_args = Seq2SeqTrainingArguments(
    save_steps=500,              # Save every 500 steps
    save_total_limit=3,          # Keep only 3 checkpoints
    load_best_model_at_end=True,
)
```

### If disconnected, resume training:

```python
# In the training cell, replace:
trainer.train()

# With:
trainer.train(resume_from_checkpoint=True)
```

This will automatically find the latest checkpoint and continue from there!

---

## Strategy 2: Keep Colab Alive (Prevent Idle Timeout)

### Method 1: Browser Console Script (RECOMMENDED)

Press `F12` in your browser, go to Console tab, paste this:

```javascript
function ClickConnect() {
    console.log("Keeping Colab alive...");
    document.querySelector("colab-toolbar-button#connect").click();
}

// Click every 60 seconds
setInterval(ClickConnect, 60000);
```

### Method 2: Python Keep-Alive (in notebook)

Add this cell and run it:

```python
# Keep Colab alive by printing every 5 minutes
import time
from IPython.display import clear_output

def keep_alive():
    while True:
        time.sleep(300)  # 5 minutes
        clear_output()
        print("Still training... ⏰")

# Run in background (optional)
import threading
thread = threading.Thread(target=keep_alive, daemon=True)
thread.start()
```

### Method 3: Auto-Click Extension

Install browser extension: **Colab Auto Clicker** or **Auto Refresh**

---

## Strategy 3: Save to Google Drive (CRITICAL)

### Mount Google Drive at the start:

```python
from google.colab import drive
drive.mount('/content/drive')

# Change output directory to Drive
training_args = Seq2SeqTrainingArguments(
    output_dir="/content/drive/MyDrive/whisper-swedish-medium-lora",
    # ... rest of config
)
```

**Benefits:**
- Checkpoints saved to Drive (persistent)
- Can resume even after complete disconnection
- Can download checkpoints anytime

---

## Strategy 4: Reduce Training Time

### Option A: Train Base Model Instead (2-3 hours)

```python
model_name = "KBLab/kb-whisper-base"  # Instead of medium
```

**Pros:**
- Fits in one Colab session
- Still good accuracy
- Less memory usage

**Cons:**
- Slightly lower accuracy than medium

### Option B: Reduce Epochs

```python
training_args = Seq2SeqTrainingArguments(
    num_train_epochs=2,  # Instead of 3
    # This reduces training time to ~4-5 hours
)
```

### Option C: Use Fewer Training Samples

```python
# Use only 50% of data
train_dataset = train_dataset.select(range(len(train_dataset) // 2))
```

---

## Strategy 5: Train in Multiple Sessions

### Session 1: Train for 2-3 hours
```python
training_args = Seq2SeqTrainingArguments(
    max_steps=2000,  # Stop after 2000 steps
    output_dir="/content/drive/MyDrive/whisper-training",
)
trainer.train()
```

### Session 2: Resume and continue
```python
training_args = Seq2SeqTrainingArguments(
    max_steps=4000,  # Continue to 4000 steps
    output_dir="/content/drive/MyDrive/whisper-training",
)
trainer.train(resume_from_checkpoint=True)
```

### Session 3: Final training
```python
training_args = Seq2SeqTrainingArguments(
    num_train_epochs=3,  # Complete all epochs
    output_dir="/content/drive/MyDrive/whisper-training",
)
trainer.train(resume_from_checkpoint=True)
```

---

## Strategy 6: Optimal Training Schedule

### Best times to train on Colab Free:

**✅ Good times (less crowded):**
- Late night (11 PM - 6 AM your timezone)
- Early morning (6 AM - 9 AM)
- Weekdays during work hours

**❌ Avoid:**
- Peak hours (6 PM - 11 PM)
- Weekends
- When everyone is training models 😄

---

## Strategy 7: Use Kaggle as Backup

Kaggle offers similar free GPU with different limits:

**Kaggle Advantages:**
- 30 hours/week GPU quota
- More stable than Colab
- Can run multiple sessions

**How to use:**
1. Upload notebook to Kaggle
2. Enable GPU
3. Train there if Colab disconnects

---

## Complete Workflow for Colab Free

### 1. Setup (First Session)

```python
# Mount Drive
from google.colab import drive
drive.mount('/content/drive')

# Install packages
!pip install datasets transformers accelerate peft bitsandbytes librosa ctranslate2

# Load dataset and model
# ... (as in notebook)

# Configure training with Drive
training_args = Seq2SeqTrainingArguments(
    output_dir="/content/drive/MyDrive/whisper-swedish-lora",
    save_steps=500,
    save_total_limit=3,
    num_train_epochs=3,
    # ... rest
)
```

### 2. Start Training

```python
# Start training
trainer.train()
```

### 3. If Disconnected - Resume

```python
# Reconnect to Colab
# Re-run setup cells (mount Drive, install packages, load model)

# Resume from checkpoint
trainer.train(resume_from_checkpoint=True)
```

### 4. Monitor Progress

```python
# Check what checkpoints exist
!ls -lh /content/drive/MyDrive/whisper-swedish-lora/checkpoint-*

# Check training progress
!tail -n 50 /content/drive/MyDrive/whisper-swedish-lora/trainer_state.json
```

---

## Emergency Recovery Plan

### If Colab disconnects during training:

**Step 1: Don't panic!** Your checkpoints are saved.

**Step 2: Reconnect**
- Open the same notebook
- Get a new GPU session

**Step 3: Re-run setup cells**
```python
# Mount Drive
from google.colab import drive
drive.mount('/content/drive')

# Install packages (quick, ~2 min)
!pip install -q datasets transformers accelerate peft bitsandbytes

# Load model and processor
from transformers import WhisperProcessor, WhisperForConditionalGeneration
processor = WhisperProcessor.from_pretrained("KBLab/kb-whisper-medium")
model = WhisperForConditionalGeneration.from_pretrained(
    "KBLab/kb-whisper-medium",
    load_in_8bit=True,
    device_map="auto"
)

# Apply LoRA
from peft import LoraConfig, get_peft_model, prepare_model_for_kbit_training
model = prepare_model_for_kbit_training(model)
lora_config = LoraConfig(r=32, lora_alpha=64, ...)
model = get_peft_model(model, lora_config)

# Load dataset (cached, fast)
# ... load train_dataset and test_dataset

# Setup trainer with SAME config
training_args = Seq2SeqTrainingArguments(
    output_dir="/content/drive/MyDrive/whisper-swedish-lora",
    # ... SAME settings as before
)
trainer = Seq2SeqTrainer(...)
```

**Step 4: Resume training**
```python
trainer.train(resume_from_checkpoint=True)
```

**Done!** Training continues from where it stopped.

---

## Pro Tips

### 1. Check GPU availability before starting
```python
import torch
print(f"GPU: {torch.cuda.get_device_name(0) if torch.cuda.is_available() else 'None'}")
print(f"Memory: {torch.cuda.get_device_properties(0).total_memory / 1e9:.1f} GB")
```

### 2. Monitor training in real-time
```python
# Use TensorBoard
%load_ext tensorboard
%tensorboard --logdir /content/drive/MyDrive/whisper-swedish-lora
```

### 3. Set up email notifications (optional)
```python
# Get notified when training completes
!pip install -q notify-run
from notify_run import Notify
notify = Notify()
notify.send("Training complete!")
```

### 4. Estimate time remaining
```python
# After a few steps, check speed
# If 1 step = 6 seconds, 3750 steps = 6.25 hours
```

### 5. Save intermediate models
```python
# Every 1000 steps, save a backup
if trainer.state.global_step % 1000 == 0:
    model.save_pretrained(f"/content/drive/MyDrive/backup-{trainer.state.global_step}")
```

---

## Realistic Training Plan for Colab Free

### Plan A: Single Session (if lucky)
- Start training at night
- Use keep-alive script
- Hope for no disconnection
- **Success rate: 40-50%**

### Plan B: Two Sessions (more reliable)
- **Session 1** (4 hours): Train to step 2000
- **Session 2** (4 hours): Resume and complete
- **Success rate: 80-90%**

### Plan C: Three Sessions (safest)
- **Session 1** (2-3 hours): Train to step 1500
- **Session 2** (2-3 hours): Resume to step 3000
- **Session 3** (2-3 hours): Complete training
- **Success rate: 95%+**

---

## Alternative: Use Colab Pro

If you need guaranteed completion:

**Colab Pro ($10/month):**
- 24-hour sessions
- Better GPU (V100/A100)
- Faster training (3-4 hours)
- Priority access

**Worth it if:**
- You train multiple models
- Need reliability
- Time is valuable

---

## Summary: Best Practices

✅ **DO:**
1. Save to Google Drive
2. Use checkpoint saving (every 500 steps)
3. Keep browser tab active
4. Train during off-peak hours
5. Be ready to resume if disconnected

❌ **DON'T:**
1. Train without Drive mounting
2. Close browser tab
3. Ignore disconnection warnings
4. Train during peak hours
5. Panic if disconnected (just resume!)

---

## Quick Checklist Before Starting

- [ ] Google Drive mounted
- [ ] Output directory points to Drive
- [ ] `save_steps=500` configured
- [ ] Keep-alive script running
- [ ] Browser tab stays open
- [ ] Training during off-peak hours
- [ ] Know how to resume from checkpoint

---

## Expected Timeline

```
Session 1 (Start):
├─ Setup: 30 min
├─ Training: 3-4 hours
└─ Checkpoint: step-2000 saved ✓

[Disconnection happens]

Session 2 (Resume):
├─ Setup: 10 min (faster, cached)
├─ Resume training: 3-4 hours
└─ Complete! ✓

Total time: 7-9 hours (across 2 sessions)
```

---

## Bottom Line

**Yes, you CAN train on Colab Free!**

The key is:
1. **Save checkpoints frequently** (every 500 steps)
2. **Use Google Drive** for persistence
3. **Be prepared to resume** if disconnected
4. **Keep browser active** to prevent idle timeout

With these strategies, you can successfully train the medium model even with Colab's limitations. It might take 2-3 sessions instead of 1, but it's totally doable!

🎯 **Most important**: The notebook already has checkpoint saving configured. Just mount Google Drive and you're good to go!
