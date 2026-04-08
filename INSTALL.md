# 🚀 Installation & Setup Guide

This guide will help you set up the NIFTY 50 Stock Prediction System on any computer with Python installed.

## Requirements

Before you start, ensure you have:

- **Python 3.9 or higher** (download from [python.org](https://www.python.org/downloads/))
- **pip** (comes with Python)
- **4GB RAM minimum** (8GB+ recommended for ML training)
- **Internet connection** (for downloading dependencies and fetching stock data)
- **2GB free disk space** (for dependencies, data, and models)

## Quick Start (5 minutes)

### 1. Open Terminal/PowerShell in the Project Folder

**Windows (PowerShell):**
```powershell
# Navigate to the project directory
cd "C:\path\to\nifty50_prediction_system"

# Or use Windows Explorer: Right-click in the folder → Open PowerShell window here
```

**Mac/Linux:**
```bash
cd /path/to/nifty50_prediction_system
```

### 2. Create Virtual Environment

This step isolates project dependencies from your system Python.

**Windows (PowerShell):**
```powershell
python -m venv venv
venv\Scripts\Activate.ps1
```

**Mac/Linux (Bash/Zsh):**
```bash
python3 -m venv venv
source venv/bin/activate
```

**Note:** If you see an error on Windows about execution policies, run:
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

### 3. Install Dependencies

```bash
# Install all production packages
pip install -r requirements.txt
```

**This will install:**
- Data processing: pandas, numpy, scipy
- Web framework: FastAPI, Uvicorn
- Machine Learning: scikit-learn, XGBoost, SHAP
- Data fetching: yfinance
- Utilities: python-dotenv, tqdm, matplotlib

Installation takes 2-5 minutes depending on internet speed.

### 4. Run the Application

```bash
# Start the web server
python -m uvicorn frontend.web_app:app --host 0.0.0.0 --port 8501 --reload
```

**Output should show:**
```
INFO:     Uvicorn running on http://127.0.0.1:8501
INFO:     Application startup complete
```

### 5. Open in Browser

Visit: **http://localhost:8501**

You should see the NIFTY 50 Stock Lab dashboard.

---

## Alternative: Using Batch Scripts (Windows Only)

We provide scripts to automate the setup:

```powershell
# First-time setup only
.\run.bat
```

This script:
1. Creates virtual environment
2. Installs dependencies
3. Starts the web server
4. Opens browser automatically

---

## Troubleshooting

### Issue: "python: command not found" or "python is not recognized"

**Solution:** Python is not in your system PATH. 

- Reinstall Python and **CHECK the box "Add python.exe to PATH"**
- Or specify full path: `C:\Users\YourName\AppData\Local\Programs\Python\Python311\python.exe`

### Issue: "Permission denied" on Mac/Linux when activating venv

**Solution:**
```bash
chmod +x venv/bin/activate
source venv/bin/activate
```

### Issue: "ModuleNotFoundError" when running the app

**Solution:** Make sure virtual environment is activated:
```bash
# Windows
venv\Scripts\Activate.ps1

# Mac/Linux
source venv/bin/activate
```

### Issue: "Port 8501 already in use"

**Solution:** Use a different port:
```bash
python -m uvicorn frontend.web_app:app --host 0.0.0.0 --port 8502
```

Then visit: http://localhost:8502

### Issue: SSL certificate error when downloading data

**Solution:** 
```bash
pip install --upgrade certifi
```

---

## Development Setup (Optional)

To contribute or modify the code:

```bash
# Install development tools
pip install -r requirements-dev.txt

# Format code
black .

# Run tests
pytest

# Check code quality
pylint backend/ frontend/
```

---

## Environment Configuration (Optional)

Create a `.env` file in the project root for custom settings:

```bash
# Copy the template
cp .env.example .env

# Edit .env with your settings
```

Available options:
- `ML_USE_GPU=auto` - Use GPU for ML (auto/true/false)
- `DATA_LOOKBACK_DAYS=365` - Historical data period
- `API_PORT=8501` - Change server port

---

## File Size & Disk Requirements

After installation, expect:

| Component | Size |
|-----------|------|
| Virtual Environment | ~400MB |
| Dependencies | ~150MB |
| Data (first run) | ~50MB-200MB |
| **Total** | **~600MB-750MB** |

---

## Next Steps

1. **Explore the Dashboard:** Navigate around the web interface
2. **Get Stock Predictions:** Enter a ticker (e.g., `RELIANCE.NS`)
3. **Use Python API:** See [QUICKSTART.md](QUICKSTART.md)
4. **Run Tests:** `pytest`

---

## Uninstalling

To completely remove the project:

```bash
# Remove dependencies without affecting system Python
rm -rf venv  # Mac/Linux
rmdir /s venv  # Windows PowerShell
```

Then delete the project folder.

---

## Getting Help

- Check [QUICKSTART.md](QUICKSTART.md) for usage examples
- See [KNOWN_ISSUES.md](KNOWN_ISSUES.md) for common problems
- Review [README.md](README.md) for project overview

---

**Happy analyzing! 📊**
