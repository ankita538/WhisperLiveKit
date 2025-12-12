# WhisperLiveKit Deployment Guide

## Overview

WhisperLiveKit can be deployed on various platforms. Here's a complete guide for different deployment options.

---

## 🎯 Quick Answer: GPU Requirements

### Do you need GPU?

**For real-time transcription: YES (recommended)**
- Whisper models are compute-intensive
- CPU-only is too slow for real-time use
- GPU provides 10-50x faster inference

**CPU-only option:**
- Possible but very slow (5-10 seconds delay)
- Only suitable for offline/batch processing
- Not recommended for live transcription

---

## 🌐 Deployment Options

### Option 1: Cloud Platforms with GPU (Recommended)

#### A. **Hugging Face Spaces** (FREE GPU available!)

**Pros:**
- ✅ Free GPU (T4) available
- ✅ Easy deployment
- ✅ Built-in hosting
- ✅ No credit card needed

**Cons:**
- ⚠️ Limited to 16GB RAM
- ⚠️ May sleep after inactivity

**How to deploy:**

1. Create account on [huggingface.co](https://huggingface.co)
2. Create new Space (Gradio or Docker)
3. Upload your code
4. Select GPU hardware (T4 - free)

**Example `app.py`:**
```python
import gradio as gr
from whisperlivekit import TranscriptionEngine

engine = TranscriptionEngine(
    lan='sv',
    backend='faster-whisper',
    model_path='./your-model',
    backend_policy='simulstreaming'
)

def transcribe(audio):
    # Your transcription logic
    return result

demo = gr.Interface(fn=transcribe, inputs="audio", outputs="text")
demo.launch()
```

**Cost:** FREE (with T4 GPU)

---

#### B. **Railway.app**

**Pros:**
- ✅ Easy deployment
- ✅ Auto-scaling
- ✅ Good for production

**Cons:**
- ❌ No free GPU tier
- 💰 GPU costs ~$0.50/hour

**How to deploy:**

1. Create `railway.toml`:
```toml
[build]
builder = "DOCKERFILE"

[deploy]
startCommand = "python -m whisperlivekit.basic_server"
```

2. Connect GitHub repo
3. Deploy

**Cost:** ~$360/month (24/7 GPU)

---

#### C. **Render.com**

**Pros:**
- ✅ Simple deployment
- ✅ Free tier available (CPU only)

**Cons:**
- ❌ No GPU support
- ⚠️ CPU-only is too slow for real-time

**Cost:** FREE (CPU) or $7-25/month (better CPU)

---

#### D. **Google Cloud Run** (with GPU)

**Pros:**
- ✅ Pay per use
- ✅ Auto-scaling
- ✅ Production-ready

**Cons:**
- 💰 GPU costs add up
- 🔧 More complex setup

**Cost:** ~$0.50-1.00/hour when running

---

#### E. **AWS EC2** (with GPU)

**Pros:**
- ✅ Full control
- ✅ Various GPU options
- ✅ Production-ready

**Cons:**
- 💰 Expensive
- 🔧 Complex setup

**GPU Instances:**
- `g4dn.xlarge`: ~$0.50/hour (T4 GPU)
- `g5.xlarge`: ~$1.00/hour (A10G GPU)

**Cost:** ~$360-720/month (24/7)

---

#### F. **Azure** (with GPU)

**Pros:**
- ✅ Enterprise-grade
- ✅ Good GPU options

**Cons:**
- 💰 Expensive
- 🔧 Complex setup

**Cost:** Similar to AWS

---

### Option 2: Specialized AI Platforms

#### A. **Replicate.com**

**Pros:**
- ✅ Pay per second
- ✅ Auto-scaling
- ✅ Easy deployment

**Cons:**
- 💰 Can be expensive for high usage

**How to deploy:**

1. Create `cog.yaml`:
```yaml
build:
  gpu: true
  python_version: "3.10"
  python_packages:
    - whisperlivekit
predict: "predict.py:Predictor"
```

2. Deploy with Cog

**Cost:** ~$0.0002/second (~$0.72/hour when running)

---

#### B. **Modal.com**

**Pros:**
- ✅ Serverless GPU
- ✅ Pay per use
- ✅ Easy scaling

**Cost:** ~$0.60/hour GPU time

---

### Option 3: Self-Hosted (Your Own Server)

#### A. **Your Own GPU Server**

**Pros:**
- ✅ Full control
- ✅ No recurring costs (after hardware)
- ✅ Best for high usage

**Cons:**
- 💰 High upfront cost
- 🔧 Maintenance required

**Hardware needed:**
- GPU: NVIDIA RTX 3060+ (12GB VRAM)
- RAM: 16GB+
- Storage: 50GB+

**Cost:** $500-2000 one-time (hardware)

---

#### B. **Vast.ai** (Rent GPU)

**Pros:**
- ✅ Cheap GPU rental
- ✅ Various GPU options

**Cons:**
- ⚠️ Less reliable
- 🔧 Manual setup

**Cost:** ~$0.10-0.30/hour

---

## 💰 Cost Comparison

| Platform | GPU | Cost (24/7) | Cost (8h/day) | Best For |
|----------|-----|-------------|---------------|----------|
| **Hugging Face** | T4 | FREE | FREE | Testing, demos |
| **Replicate** | A40 | ~$520/mo | ~$175/mo | Production |
| **Railway** | T4 | ~$360/mo | ~$120/mo | Small apps |
| **AWS EC2** | T4 | ~$360/mo | ~$120/mo | Enterprise |
| **Vast.ai** | RTX 3090 | ~$70/mo | ~$25/mo | Budget |
| **Own Server** | RTX 3060 | $0 | $0 | High usage |

---

## 🚀 Recommended Deployment Strategy

### For Testing/Demo:
**→ Hugging Face Spaces (FREE)**
- Perfect for showcasing
- No cost
- Easy setup

### For Small Production:
**→ Replicate or Modal**
- Pay per use
- Auto-scaling
- Good for <1000 users

### For Medium Production:
**→ Railway or AWS EC2**
- Dedicated GPU
- Predictable costs
- Good for 1000-10000 users

### For High Traffic:
**→ Own GPU Server or AWS with auto-scaling**
- Best performance
- Most cost-effective at scale
- Good for 10000+ users

---

## 📋 Deployment Steps (Hugging Face - FREE)

### Step 1: Prepare Your Model

```bash
# After training, you have:
./whisper-swedish-medium-ct2/
```

### Step 2: Create Hugging Face Space

1. Go to [huggingface.co/spaces](https://huggingface.co/spaces)
2. Click "Create new Space"
3. Choose:
   - Name: `swedish-whisper-live`
   - License: Apache 2.0
   - SDK: Gradio
   - Hardware: T4 GPU (free)

### Step 3: Upload Files

Create these files in your Space:

**`app.py`:**
```python
import gradio as gr
from whisperlivekit import TranscriptionEngine
import numpy as np

# Initialize engine
engine = TranscriptionEngine(
    lan='sv',
    backend='faster-whisper',
    model_path='./model',  # Your uploaded model
    backend_policy='simulstreaming',
    transcription=True,
    diarization=False
)

def transcribe_audio(audio):
    """Transcribe audio file."""
    if audio is None:
        return "No audio provided"
    
    # Process audio
    sr, audio_data = audio
    
    # Convert to float32
    if audio_data.dtype == np.int16:
        audio_data = audio_data.astype(np.float32) / 32768.0
    
    # Transcribe
    result = engine.process_audio(audio_data, sr)
    
    return result['text']

# Create Gradio interface
demo = gr.Interface(
    fn=transcribe_audio,
    inputs=gr.Audio(source="microphone", type="numpy"),
    outputs="text",
    title="Swedish Whisper Live Transcription",
    description="Real-time Swedish speech-to-text using fine-tuned Whisper model"
)

if __name__ == "__main__":
    demo.launch()
```

**`requirements.txt`:**
```
whisperlivekit
gradio
numpy
```

**`README.md`:**
```markdown
# Swedish Whisper Live Transcription

Real-time Swedish speech-to-text using fine-tuned KBLab Whisper model.

## Usage

1. Click microphone icon
2. Speak in Swedish
3. Get transcription
```

### Step 4: Upload Your Model

```bash
# In your Space, create model directory
mkdir model

# Upload your CTranslate2 model files
# (config.json, model.bin, vocabulary.txt, etc.)
```

### Step 5: Enable GPU

1. Go to Space settings
2. Select "T4 GPU" (free tier)
3. Save

### Step 6: Deploy

Space will automatically build and deploy!

**Your app will be live at:**
`https://huggingface.co/spaces/YOUR_USERNAME/swedish-whisper-live`

---

## 🔧 Advanced: Docker Deployment

### Dockerfile

```dockerfile
FROM nvidia/cuda:11.8.0-cudnn8-runtime-ubuntu22.04

# Install Python
RUN apt-get update && apt-get install -y python3 python3-pip

# Install WhisperLiveKit
RUN pip3 install whisperlivekit

# Copy your model
COPY ./model /app/model

# Copy server code
COPY ./server.py /app/server.py

WORKDIR /app

# Expose port
EXPOSE 8000

# Run server
CMD ["python3", "-m", "whisperlivekit.basic_server", \
     "--backend", "faster-whisper", \
     "--model-path", "/app/model", \
     "--language", "sv"]
```

### Deploy with Docker

```bash
# Build
docker build -t whisper-swedish .

# Run locally
docker run --gpus all -p 8000:8000 whisper-swedish

# Push to registry
docker tag whisper-swedish your-registry/whisper-swedish
docker push your-registry/whisper-swedish
```

---

## 🌍 About Carmy.ai

I couldn't find specific information about "carmy.ai" as a deployment platform. 

**If carmy.ai is:**

### A. A Custom Platform
- Contact their support for deployment docs
- Ask about GPU availability
- Check their pricing

### B. A Typo - Did you mean:
- **Vercel** (vercel.com) - No GPU support
- **Heroku** (heroku.com) - No GPU support  
- **Fly.io** (fly.io) - GPU support available

### C. Your Own Domain
- You can deploy on any platform above
- Point your domain to the deployment
- Use reverse proxy (nginx/caddy)

---

## 💡 Recommendations

### For Your Use Case:

**Best Option: Hugging Face Spaces**
- ✅ FREE GPU (T4)
- ✅ Easy deployment
- ✅ Perfect for Swedish transcription
- ✅ Can handle moderate traffic
- ✅ No credit card needed

**Steps:**
1. Upload trained model to HF Space
2. Create simple Gradio interface
3. Enable T4 GPU (free)
4. Deploy!

**Alternative: Replicate**
- Pay only when used
- Better for production
- ~$0.0002/second

---

## 📊 Traffic Estimation

### How many users can you handle?

**Hugging Face (T4 GPU):**
- ~5-10 concurrent users
- Good for demos/testing

**Dedicated GPU (Railway/AWS):**
- ~20-50 concurrent users
- Good for small production

**Multiple GPUs:**
- 100+ concurrent users
- Enterprise scale

---

## 🔐 Security Considerations

1. **API Keys**: Use environment variables
2. **Rate Limiting**: Prevent abuse
3. **HTTPS**: Always use SSL
4. **Authentication**: Add if needed
5. **Monitoring**: Track usage

---

## 📈 Scaling Strategy

### Start Small:
1. Deploy on Hugging Face (free)
2. Test with real users
3. Monitor usage

### Scale Up:
1. Move to Replicate (pay per use)
2. Add caching
3. Optimize model

### Scale Out:
1. Multiple GPU instances
2. Load balancer
3. CDN for static assets

---

## 🎯 Final Recommendation

**For Swedish Whisper transcription:**

1. **Start with Hugging Face Spaces** (FREE)
   - Perfect for testing
   - No cost
   - Easy setup

2. **If you get traction, move to Replicate**
   - Pay per use
   - Auto-scaling
   - Production-ready

3. **For high traffic, consider AWS/own server**
   - More control
   - Better economics at scale

**You don't need to pay for GPU initially!** Start with Hugging Face's free T4 GPU.

---

## 📞 Need Help?

If "carmy.ai" is a specific platform you want to use:
1. Check their documentation
2. Contact their support
3. Ask about GPU availability
4. Share their deployment guide

I can help you deploy to any platform once we know the specifics!
