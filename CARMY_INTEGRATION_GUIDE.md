# Carmy.ai Website Integration Guide

## Goal
Add a microphone button to https://carmy.ai/mechanic that allows users to:
1. Select language (English or Swedish)
2. Click microphone to record
3. Get real-time transcription

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    Carmy.ai Website                         │
│                  (https://carmy.ai/mechanic)                │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  [Language Selector: EN | SV]  [🎤 Mic Button]      │  │
│  │                                                       │  │
│  │  [Transcription appears here...]                     │  │
│  └──────────────────────────────────────────────────────┘  │
│                          ↓                                  │
│                    WebSocket/API                            │
└─────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│              WhisperLiveKit Backend Server                  │
│                  (Hosted on Cloud)                          │
│                                                             │
│  • Receives audio stream                                   │
│  • Transcribes in real-time                                │
│  • Returns text                                            │
└─────────────────────────────────────────────────────────────┘
```

---

## Solution 1: Frontend Widget (Easiest)

### Step 1: Add HTML to Your Website

Add this code to your Carmy.ai mechanic page (before the arrow button):

```html
<!-- Transcription Widget -->
<div id="transcription-widget" style="margin: 20px 0;">
    <!-- Language Selector -->
    <div style="margin-bottom: 10px;">
        <label>Select Language:</label>
        <select id="language-select" style="padding: 8px; margin: 0 10px;">
            <option value="en">English</option>
            <option value="sv">Swedish</option>
        </select>
    </div>
    
    <!-- Microphone Button -->
    <button id="mic-button" style="
        padding: 15px 30px;
        font-size: 16px;
        background: #4CAF50;
        color: white;
        border: none;
        border-radius: 8px;
        cursor: pointer;
        display: flex;
        align-items: center;
        gap: 10px;
    ">
        <span id="mic-icon">🎤</span>
        <span id="mic-text">Start Recording</span>
    </button>
    
    <!-- Status -->
    <div id="status" style="margin-top: 10px; color: #666;"></div>
    
    <!-- Transcription Output -->
    <div id="transcription-output" style="
        margin-top: 20px;
        padding: 15px;
        background: #f5f5f5;
        border-radius: 8px;
        min-height: 100px;
        font-size: 16px;
    "></div>
</div>

<!-- Include the JavaScript -->
<script src="https://cdn.jsdelivr.net/npm/whisperlivekit-web@latest/dist/whisperlivekit.min.js"></script>
<script src="./transcription-widget.js"></script>
```

### Step 2: Create JavaScript File (`transcription-widget.js`)

```javascript
// Transcription Widget for Carmy.ai
class TranscriptionWidget {
    constructor() {
        this.isRecording = false;
        this.mediaRecorder = null;
        this.audioChunks = [];
        this.websocket = null;
        
        // Backend URL (you'll deploy this)
        this.backendUrl = 'wss://your-backend-url.com/transcribe';
        
        this.init();
    }
    
    init() {
        // Get elements
        this.micButton = document.getElementById('mic-button');
        this.micIcon = document.getElementById('mic-icon');
        this.micText = document.getElementById('mic-text');
        this.languageSelect = document.getElementById('language-select');
        this.status = document.getElementById('status');
        this.output = document.getElementById('transcription-output');
        
        // Add event listeners
        this.micButton.addEventListener('click', () => this.toggleRecording());
        
        // Set initial message
        this.output.textContent = 'Select language and click microphone to start...';
    }
    
    async toggleRecording() {
        if (!this.isRecording) {
            await this.startRecording();
        } else {
            this.stopRecording();
        }
    }
    
    async startRecording() {
        try {
            // Request microphone access
            const stream = await navigator.mediaDevices.getUserMedia({ audio: true });
            
            // Get selected language
            const language = this.languageSelect.value;
            
            // Connect to backend
            this.connectWebSocket(language);
            
            // Setup media recorder
            this.mediaRecorder = new MediaRecorder(stream);
            
            this.mediaRecorder.ondataavailable = (event) => {
                if (event.data.size > 0 && this.websocket?.readyState === WebSocket.OPEN) {
                    // Send audio chunk to backend
                    this.websocket.send(event.data);
                }
            };
            
            // Start recording (send chunks every 100ms)
            this.mediaRecorder.start(100);
            
            // Update UI
            this.isRecording = true;
            this.micButton.style.background = '#f44336';
            this.micIcon.textContent = '⏹️';
            this.micText.textContent = 'Stop Recording';
            this.status.textContent = `Recording in ${language === 'en' ? 'English' : 'Swedish'}...`;
            this.output.textContent = '';
            
        } catch (error) {
            console.error('Error starting recording:', error);
            this.status.textContent = 'Error: Could not access microphone';
        }
    }
    
    stopRecording() {
        if (this.mediaRecorder) {
            this.mediaRecorder.stop();
            this.mediaRecorder.stream.getTracks().forEach(track => track.stop());
        }
        
        if (this.websocket) {
            this.websocket.close();
        }
        
        // Update UI
        this.isRecording = false;
        this.micButton.style.background = '#4CAF50';
        this.micIcon.textContent = '🎤';
        this.micText.textContent = 'Start Recording';
        this.status.textContent = 'Recording stopped';
    }
    
    connectWebSocket(language) {
        // Connect to backend with language parameter
        this.websocket = new WebSocket(`${this.backendUrl}?language=${language}`);
        
        this.websocket.onopen = () => {
            console.log('Connected to transcription server');
        };
        
        this.websocket.onmessage = (event) => {
            // Receive transcription from backend
            const data = JSON.parse(event.data);
            
            if (data.text) {
                // Append transcription to output
                this.output.textContent += data.text + ' ';
            }
        };
        
        this.websocket.onerror = (error) => {
            console.error('WebSocket error:', error);
            this.status.textContent = 'Error: Connection failed';
        };
        
        this.websocket.onclose = () => {
            console.log('Disconnected from transcription server');
        };
    }
}

// Initialize widget when page loads
document.addEventListener('DOMContentLoaded', () => {
    new TranscriptionWidget();
});
```

---

## Solution 2: Backend Server Setup

### Option A: Deploy on Hugging Face (FREE)

**Step 1: Create Space**

1. Go to [huggingface.co/spaces](https://huggingface.co/spaces)
2. Create new Space
3. Choose "Gradio" SDK
4. Enable T4 GPU (free)

**Step 2: Create `app.py`**

```python
import gradio as gr
from whisperlivekit import TranscriptionEngine
import numpy as np

# Initialize engines for both languages
engines = {
    'en': TranscriptionEngine(
        lan='en',
        backend='faster-whisper',
        model_size='base',
        backend_policy='simulstreaming'
    ),
    'sv': TranscriptionEngine(
        lan='sv',
        backend='faster-whisper',
        model_path='./swedish-model',  # Your fine-tuned model
        backend_policy='simulstreaming'
    )
}

def transcribe(audio, language):
    """Transcribe audio in selected language."""
    if audio is None:
        return ""
    
    sr, audio_data = audio
    
    # Convert to float32
    if audio_data.dtype == np.int16:
        audio_data = audio_data.astype(np.float32) / 32768.0
    
    # Select engine based on language
    engine = engines.get(language, engines['en'])
    
    # Transcribe
    result = engine.process_audio(audio_data, sr)
    
    return result.get('text', '')

# Create Gradio interface
demo = gr.Interface(
    fn=transcribe,
    inputs=[
        gr.Audio(source="microphone", type="numpy", streaming=True),
        gr.Radio(["en", "sv"], label="Language", value="en")
    ],
    outputs="text",
    title="Multi-language Transcription",
    description="Real-time transcription in English and Swedish",
    live=True
)

demo.launch()
```

**Step 3: Get API URL**

After deployment, you'll get a URL like:
`https://huggingface.co/spaces/YOUR_USERNAME/transcription`

**Step 4: Update Frontend**

In `transcription-widget.js`, update:
```javascript
this.backendUrl = 'wss://YOUR_USERNAME-transcription.hf.space/queue/join';
```

---

### Option B: Deploy on Your Own Server

**Step 1: Setup Server**

```bash
# Install WhisperLiveKit
pip install whisperlivekit

# Run server
python -m whisperlivekit.basic_server \
    --backend faster-whisper \
    --model-path ./your-model \
    --language auto \
    --host 0.0.0.0 \
    --port 8000
```

**Step 2: Setup Nginx Reverse Proxy**

```nginx
server {
    listen 443 ssl;
    server_name transcribe.carmy.ai;
    
    ssl_certificate /path/to/cert.pem;
    ssl_certificate_key /path/to/key.pem;
    
    location / {
        proxy_pass http://localhost:8000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
    }
}
```

**Step 3: Update Frontend**

```javascript
this.backendUrl = 'wss://transcribe.carmy.ai/transcribe';
```

---

## Solution 3: Simple REST API (No WebSocket)

If WebSocket is complex, use simple REST API:

### Frontend (Simpler)

```javascript
async function transcribeAudio(audioBlob, language) {
    const formData = new FormData();
    formData.append('audio', audioBlob);
    formData.append('language', language);
    
    const response = await fetch('https://your-backend.com/transcribe', {
        method: 'POST',
        body: formData
    });
    
    const result = await response.json();
    return result.text;
}

// Usage
micButton.addEventListener('click', async () => {
    // Record audio
    const audioBlob = await recordAudio();
    
    // Get language
    const language = languageSelect.value;
    
    // Transcribe
    const text = await transcribeAudio(audioBlob, language);
    
    // Display
    output.textContent = text;
});
```

### Backend API

```python
from fastapi import FastAPI, File, UploadFile, Form
from whisperlivekit import TranscriptionEngine
import io
import soundfile as sf

app = FastAPI()

engines = {
    'en': TranscriptionEngine(lan='en', backend='faster-whisper'),
    'sv': TranscriptionEngine(lan='sv', backend='faster-whisper', model_path='./swedish-model')
}

@app.post("/transcribe")
async def transcribe(
    audio: UploadFile = File(...),
    language: str = Form(...)
):
    # Read audio
    audio_bytes = await audio.read()
    audio_data, sr = sf.read(io.BytesIO(audio_bytes))
    
    # Transcribe
    engine = engines.get(language, engines['en'])
    result = engine.process_audio(audio_data, sr)
    
    return {"text": result.get('text', '')}
```

---

## Complete Integration Steps

### 1. Deploy Backend (Choose One)

**Option A: Hugging Face (FREE, Easiest)**
- Create Space with Gradio
- Upload your Swedish model
- Enable T4 GPU
- Get API URL

**Option B: Railway ($)**
- Connect GitHub repo
- Deploy with GPU
- Get URL

**Option C: Your Server**
- Setup WhisperLiveKit
- Configure SSL
- Setup domain

### 2. Add to Carmy.ai Website

**In your HTML (before arrow button):**

```html
<!-- Add this where you want the mic button -->
<div id="transcription-widget">
    <select id="lang-select">
        <option value="en">English</option>
        <option value="sv">Swedish</option>
    </select>
    <button id="mic-btn">🎤 Transcribe</button>
    <div id="result"></div>
</div>

<script>
// Simple implementation
const micBtn = document.getElementById('mic-btn');
const langSelect = document.getElementById('lang-select');
const result = document.getElementById('result');

micBtn.addEventListener('click', async () => {
    // Request mic access
    const stream = await navigator.mediaDevices.getUserMedia({ audio: true });
    
    // Record audio
    const mediaRecorder = new MediaRecorder(stream);
    const chunks = [];
    
    mediaRecorder.ondataavailable = (e) => chunks.push(e.data);
    
    mediaRecorder.onstop = async () => {
        const blob = new Blob(chunks, { type: 'audio/webm' });
        
        // Send to backend
        const formData = new FormData();
        formData.append('audio', blob);
        formData.append('language', langSelect.value);
        
        const response = await fetch('YOUR_BACKEND_URL/transcribe', {
            method: 'POST',
            body: formData
        });
        
        const data = await response.json();
        result.textContent = data.text;
    };
    
    // Record for 5 seconds
    mediaRecorder.start();
    micBtn.textContent = '⏹️ Recording...';
    
    setTimeout(() => {
        mediaRecorder.stop();
        stream.getTracks().forEach(track => track.stop());
        micBtn.textContent = '🎤 Transcribe';
    }, 5000);
});
</script>
```

### 3. Style to Match Your Website

```css
#transcription-widget {
    margin: 20px 0;
    padding: 20px;
    background: #f9f9f9;
    border-radius: 8px;
}

#lang-select {
    padding: 10px;
    margin-right: 10px;
    border: 1px solid #ddd;
    border-radius: 4px;
}

#mic-btn {
    padding: 12px 24px;
    background: #4CAF50;
    color: white;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    font-size: 16px;
}

#mic-btn:hover {
    background: #45a049;
}

#result {
    margin-top: 15px;
    padding: 15px;
    background: white;
    border: 1px solid #ddd;
    border-radius: 4px;
    min-height: 60px;
}
```

---

## Quick Start (Minimal Setup)

**1. Deploy backend on Hugging Face (5 minutes)**
- Create Space
- Upload code
- Enable GPU
- Get URL

**2. Add to your website (2 minutes)**
```html
<button onclick="transcribe()">🎤 Transcribe</button>
<div id="output"></div>

<script>
async function transcribe() {
    const stream = await navigator.mediaDevices.getUserMedia({audio: true});
    // ... record and send to backend
}
</script>
```

**Done!** Users can now transcribe on your Carmy.ai website.

---

## Cost Estimate

- **Hugging Face**: FREE (T4 GPU)
- **Railway**: ~$360/month (24/7)
- **Own server**: $500-2000 one-time

**Recommendation**: Start with Hugging Face (FREE) for testing!

---

## Need Help?

I can create the complete code files for you. Just let me know:
1. Which backend option you prefer (Hugging Face recommended)
2. Your website's tech stack (WordPress, React, plain HTML?)
3. Where you want the button positioned exactly
