# .gitignore Summary for WhisperLiveKit

## What's Excluded from Git

This document summarizes what files and directories are excluded from version control to keep the repository clean and avoid pushing large files to GitHub.

### ✅ Already Excluded

#### Virtual Environments
- `myenv/` - Your local Python virtual environment
- `venv/`, `env/`, `.venv/`, `ENV/` - Standard venv names
- All Python cache: `__pycache__/`, `*.pyc`, `*.pyo`

#### Model Files & Weights (LFS)
All model file formats are excluded:
- `*.pt`, `*.pth` - PyTorch models
- `*.bin` - Binary model files
- `*.safetensors` - SafeTensors format
- `*.onnx` - ONNX models
- `*.h5`, `*.pb` - TensorFlow models
- `*.ckpt` - Checkpoint files
- `*.model`, `*.msgpack` - Other model formats
- `*.pkl`, `*.pickle` - Pickle files

#### Model Directories
- `models/` - Any models directory
- `checkpoints/`, `checkpoint/` - Training checkpoints
- `*-finetuned/` - Fine-tuned model directories
- `*-ct2/` - CTranslate2 converted models
- `*-lora/` - LoRA training outputs
- `whisper-*/` - Any whisper model directories

#### Training Outputs
- `runs/` - Training runs
- `logs/` - Log files
- `tensorboard/` - TensorBoard logs
- `wandb/` - Weights & Biases logs
- `outputs/`, `results/` - Training outputs
- `*.log` - All log files

#### Cache Directories
- `.cache/`, `**/cache/` - General cache
- `transformers_cache/` - HuggingFace transformers cache
- `huggingface/`, `**/.huggingface/` - HuggingFace cache
- `**/datasets/cache/` - Dataset cache

#### Large Media Files
- `*.wav`, `*.mp3`, `*.mp4` - Audio/video files
- `*.flac`, `*.ogg`, `*.m4a` - Audio formats
- `*.avi`, `*.wma`, `*.aac` - Video/audio formats

#### Compressed Archives
- `*-ct2.zip` - Compressed CTranslate2 models
- `*-finetuned.zip` - Compressed fine-tuned models
- `*model*.zip`, `*checkpoint*.zip` - Model archives

#### Build & Distribution
- `build/`, `dist/` - Build outputs
- `*.egg-info/` - Python package info
- `__pycache__/` - Python cache

#### IDE & OS Files
- `.DS_Store` - macOS files
- `launch.json` - VS Code debug config
- `.ipynb_checkpoints` - Jupyter checkpoints

---

## What's Included in Git

### ✅ Source Code
- `whisperlivekit/` - Main package source code
- `scripts/` - Utility scripts
- `chrome-extension/` - Browser extension

### ✅ Documentation
- `README.md`, `CONTRIBUTING.md` - Main docs
- `docs/` - Documentation files
- `*.md` - All markdown files
- Training guides (TRAINING_*.md, QUICK_START_*.md)

### ✅ Configuration
- `pyproject.toml` - Package configuration
- `.gitignore` - Git ignore rules
- `Dockerfile`, `Dockerfile.cpu` - Docker configs

### ✅ Notebooks
- `*.ipynb` - Jupyter notebooks (without outputs)
- Training notebooks for documentation

### ✅ Small Assets
- `*.png`, `*.jpg` - Documentation images
- `architecture.png`, `demo.png` - Diagrams

---

## Files to Check Before Pushing

### ⚠️ Check These
Run these commands before pushing to GitHub:

```bash
# Check for large files (>10MB)
git ls-files | xargs ls -lh | awk '$5 ~ /M$/ && $5+0 > 10 {print $9, $5}'

# Check for model files that might have been added
git ls-files | grep -E '\.(pt|pth|bin|onnx|safetensors|model)$'

# Check for cache directories
git ls-files | grep -E '(cache|checkpoint|models)/'

# Check repository size
git count-objects -vH
```

### 🚫 Never Commit
- Model weights (*.pt, *.pth, *.bin, etc.)
- Training checkpoints
- Virtual environments (myenv/, venv/)
- Cache directories
- Large audio/video files
- Compressed model archives

---

## If You Accidentally Committed Large Files

### Remove from Git history:
```bash
# Remove a specific file
git filter-branch --force --index-filter \
  "git rm --cached --ignore-unmatch path/to/large/file" \
  --prune-empty --tag-name-filter cat -- --all

# Or use BFG Repo-Cleaner (faster)
bfg --delete-files "*.pt"
bfg --delete-folders "models"
```

### After cleaning:
```bash
git push origin --force --all
git push origin --force --tags
```

---

## GitHub LFS (Large File Storage)

If you need to version control large files:

### Setup LFS:
```bash
# Install Git LFS
git lfs install

# Track large file types
git lfs track "*.pt"
git lfs track "*.pth"
git lfs track "*.bin"
git lfs track "*.safetensors"

# Commit .gitattributes
git add .gitattributes
git commit -m "Configure Git LFS"
```

### Note:
- GitHub LFS has storage limits (1GB free)
- Consider hosting models elsewhere (HuggingFace Hub, Google Drive)
- Document model download instructions in README

---

## Current Repository Status

### Excluded Directories:
- ✅ `myenv/` - Virtual environment (250MB+ of dependencies)
- ✅ `whisperlivekit.egg-info/` - Build artifacts
- ✅ `__pycache__/` - Python cache files

### Included Directories:
- ✅ `whisperlivekit/` - Source code (~500KB)
- ✅ `docs/` - Documentation (~50KB)
- ✅ `scripts/` - Utility scripts (~20KB)
- ✅ `chrome-extension/` - Browser extension (~30KB)

### Total Repository Size (without excluded files):
- Estimated: ~2-3 MB
- Safe to push to GitHub ✅

---

## Quick Verification

Before pushing to GitHub, run:

```bash
# Check what will be committed
git status

# Check repository size
du -sh .git

# List all tracked files
git ls-files

# Check for large files
git ls-files | xargs ls -lh | sort -k5 -hr | head -20
```

---

## Summary

✅ **Safe to push:**
- All source code
- Documentation
- Configuration files
- Small assets (<1MB)
- Notebooks (without large outputs)

❌ **Never push:**
- Model files (use HuggingFace Hub instead)
- Virtual environments
- Training outputs
- Cache directories
- Large media files

🎯 **Best Practice:**
- Keep models on HuggingFace Hub
- Document model download in README
- Use .gitignore to prevent accidents
- Check file sizes before committing
