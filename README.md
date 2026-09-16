# VisionCaption AI - Intelligent Deep Learning Image Captioning System

![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)
![Framework](https://img.shields.io/badge/Backend-Flask%203.1-green.svg)
![AI Model](https://img.shields.io/badge/AI%20Model-Salesforce%20BLIP-orange.svg)
![Database](https://img.shields.io/badge/Database-SQLAlchemy%20%7C%20MySQL%20%7C%20SQLite-blueviolet.svg)
![License](https://img.shields.io/badge/License-MIT-brightgreen.svg)

An enterprise-grade, end-to-end AI image captioning platform built with **Salesforce BLIP** (Bootstrapping Language-Image Pre-training), **PyTorch**, **Flask**, **SQLAlchemy**, and modern vanilla **HTML5 / CSS3 / JavaScript**.

---

## 🌟 Key Features

1. **Deep Learning Vision-Language Inference**:
   - Uses `Salesforce/blip-image-captioning-base` (247 million parameters) for natural language image captioning.
   - Singleton model loader with thread-safe concurrency lock and startup warmup graph pre-compilation.
2. **Multi-Style Caption Generation**:
   - **✦ Standard**: Balanced, natural description of visual elements.
   - **⚡ Short**: Concise, punchy summaries (low token budget).
   - **🔍 Detailed**: Rich, descriptive captions covering foreground and background.
   - **🎨 Creative**: Stochastic nucleus sampling with temperature variation for poetic/expressive descriptions.
3. **Multiple Candidate Variations**:
   - Generate up to 3 candidate captions per image with interactive selection cards and confidence scores.
4. **Semantic Scene Intelligence**:
   - Automated visual probing extracting **Major Objects**, **Scene & Setting**, **Actions/Activities**, and **Visual Attributes**.
5. **Caption Quality & NLP Benchmarking**:
   - Reference-free Composite Quality Score (0–100) and Quality Grade.
   - Reference-based evaluation against ground truth using **BLEU-1..4**, **ROUGE-1/2/L**, **METEOR**, and **Semantic Cosine Similarity**.
6. **Persistent Relational Storage**:
   - Dual-engine database architecture: **MySQL** (production) and **SQLite** (local zero-config fallback).
   - Normalized relational schema with cascading deletions and foreign key integrity.
7. **Production Security & Hardening**:
   - Strict filename sanitization and directory traversal prevention.
   - Binary magic byte MIME verification (`\xFF\xD8\xFF` for JPEG, `\x89PNG` for PNG, `RIFF...WEBP`).
   - 10 MB maximum upload quota enforcement (HTTP 413).
   - Universal CORS and HTTP Security Headers (`nosniff`, `SAMEORIGIN`, `1; mode=block`).
8. **Export & Sharing**:
   - Instant export of comprehensive caption reports to **TXT** and **JSON** formats.
   - One-click clipboard copy.

---

## 🏗️ System Architecture

```
[Browser Client]
  │
  ├─► caption.html  (Upload, Style Select, Multi-Variations, Semantics, NLP Benchmarks)
  ├─► history.html  (Dynamic History Loading, Delete, Clear All)
  │
  ▼
[Flask API Gateway (Port 5000)]
  │
  ├─► Middleware: API Logging, Request Timer, Security Headers (nosniff, SAMEORIGIN)
  ├─► Validators: Magic Bytes, 10MB Quota, Sanitized Filenames, Injection Protection
  │
  ├─► AI Inference Engine:
  │     ├─► Salesforce BLIP Base (PyTorch CPU / CUDA)
  │     ├─► Preprocessing: Bicubic Downscaling (MAX_IMAGE_DIM = 1200)
  │     ├─► Semantic Scene Analyzer (Visual Probing)
  │     └─► NLP Quality Evaluator (BLEU, ROUGE, METEOR, Similarity)
  │
  └─► Database Layer (SQLAlchemy ORM):
        ├─► ImageMetadata Table (Width, Height, Format, Size, File tracking)
        └─► CaptionResult Table (Captions, Style, Confidence, Semantics, Quality, Timestamps)
```

---

## 🚀 Installation & Setup Guide (From ZIP Archive or Git)

Follow these simple step-by-step instructions to run the project on any computer (**Windows**, **macOS**, or **Linux**).

### 1. Prerequisites
- **Python 3.10 or higher** (Download from [python.org](https://www.python.org/downloads/)).
  > **Note for Windows users**: During Python installation, make sure to check the box **"Add python.exe to PATH"**.
- **Internet Connection** (Required only on first run to download the open-source BLIP model weights ~990 MB from Hugging Face Hub).
- **RAM**: Minimum 4 GB RAM recommended (8 GB preferred).

---

### 2. Step-by-Step Quickstart

#### Step 1: Extract the ZIP Archive
Extract the ZIP file to your preferred folder (e.g., Desktop or Documents) and open a terminal inside that folder:
```bash
# Example directory
cd "Image captioning system"
```

#### Step 2: Create a Virtual Environment
Creating a virtual environment isolates project dependencies:
```bash
# Windows / macOS / Linux
python -m venv venv
```

#### Step 3: Activate the Virtual Environment
Activate the environment according to your operating system and terminal shell:

- **Windows PowerShell**:
  ```powershell
  .\venv\Scripts\Activate.ps1
  ```
  *(If PowerShell displays a script execution policy error, run `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` and then run the activate command again).*

- **Windows Command Prompt (cmd.exe)**:
  ```cmd
  venv\Scripts\activate.bat
  ```

- **macOS / Linux (bash/zsh)**:
  ```bash
  source venv/bin/activate
  ```

Once activated, your terminal prompt will show `(venv)`.

#### Step 4: Install Required Dependencies
Install all necessary packages with pip:
```bash
pip install -r requirements.txt
```
*(This installs Flask, PyTorch, Transformers, Pillow, SQLAlchemy, and associated utilities).*

#### Step 5: Launch the Application
Start the unified full-stack server:
```bash
python run.py
```

You will see the startup banner:
```text
============================================================
  VisionCaption AI - Deep Learning Image Captioning Platform
============================================================
  * Web Application:   http://127.0.0.1:5000
  * Caption Studio:    http://127.0.0.1:5000/caption
  * Caption History:   http://127.0.0.1:5000/history
  * Architecture/Docs: http://127.0.0.1:5000/about
  * REST API Root:     http://127.0.0.1:5000/api
============================================================
```

#### Step 6: Open in Your Web Browser
Open your browser and navigate to:
👉 **[http://127.0.0.1:5000](http://127.0.0.1:5000)** (or [http://localhost:5000](http://localhost:5000))

- **Caption Studio**: `http://127.0.0.1:5000/caption` (Upload images, pick styles, generate captions)
- **History Viewer**: `http://127.0.0.1:5000/history` (View and search previously generated captions)
- **Architecture & Docs**: `http://127.0.0.1:5000/about`

> **Unified Server Note**: `python run.py` automatically serves **both** the backend REST API and the frontend web pages on port 5000. No separate Node.js, Nginx, or secondary server is needed!

---

### 3. First-Run Model Download & Warmup
- **Automatic Model Download**: On the very first run, the system will automatically download the pre-trained Salesforce BLIP model (`Salesforce/blip-image-captioning-base`, ~990 MB) directly from Hugging Face Hub. This download happens only once and is safely cached locally on your machine (`~/.cache/huggingface/hub/`).
- **Instant Warmup**: During server startup, the model is loaded and warmed up in a background thread so that when you generate your first caption, it completes without delay.

---

### 4. Database Setup & Configuration
- **Zero-Config Default (SQLite)**: Out of the box, the application automatically creates and uses a local SQLite database at `backend/data/image_captioning.db`. No installation, user accounts, or passwords are required!
- **Optional MySQL Mode**: If you want to connect to a MySQL server:
  1. Copy `.env.example` to `.env`.
  2. Set `USE_MYSQL=true` and fill in your MySQL credentials:
     ```env
     USE_MYSQL=true
     MYSQL_HOST=localhost
     MYSQL_PORT=3306
     MYSQL_USER=root
     MYSQL_PASSWORD=your_password
     MYSQL_DB=image_captioning_db
     ```
  3. Start the application with `python run.py`. Tables will be created automatically.

---

## 📡 REST API Reference

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/` | Serves the web application homepage |
| `GET` | `/caption` | Serves the Caption Studio web interface |
| `GET` | `/history` | Serves the Caption History web interface |
| `GET` | `/about` | Serves Architecture & Documentation page |
| `GET` | `/api` | REST API service discovery and endpoints index |
| `GET` | `/api/health` | Service health status and memory usage |
| `GET` | `/api/performance/stats` | Live runtime performance metrics and device info |
| `POST` | `/api/caption` | Upload image and generate natural language caption(s) |
| `POST` | `/api/caption/regenerate` | Regenerate caption using stored result ID or image |
| `GET` | `/api/caption/<id>` | Retrieve specific caption result by ID |
| `GET` | `/api/history` | Retrieve paginated caption history (`limit`, `offset`) |
| `DELETE` | `/api/history/<id>` | Delete individual caption record |
| `DELETE` | `/api/history` | Clear all caption history |
| `POST` | `/api/evaluate` | Benchmark candidate caption against reference caption |

---

## 🧪 Verification & Automated Testing

To verify that all components are functioning properly on your system, run the test suites inside your activated virtual environment:

```bash
# 1. Complete System Acceptance Test Suite (Recommended)
python -m unittest backend/tests/test_complete_system.py

# 2. API Integration Test Suite
python -m unittest backend/tests/test_api_integration.py

# 3. Database & Relational Persistence Test Suite
python -m unittest backend/tests/test_database.py

# 4. Security & Production Hardening Test Suite
python -m unittest backend/tests/test_security.py

# 5. Performance & Optimization Test Suite
python -m unittest backend/tests/test_performance.py
```

---

## 🔧 Troubleshooting & FAQ

### Q1: "Port 5000 is already in use"
If port 5000 is occupied by another application or an old server instance:
- **Windows**:
  ```powershell
  # Find and kill the process using port 5000
  Get-NetTCPConnection -LocalPort 5000 -ErrorAction SilentlyContinue | ForEach-Object { Stop-Process -Id $_.OwningProcess -Force }
  ```
- **macOS / Linux**:
  ```bash
  lsof -ti:5000 | xargs kill -9
  ```

### Q2: "Running scripts is disabled on this system" (Windows PowerShell)
If activating the virtual environment fails with an ExecutionPolicy error:
```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\venv\Scripts\Activate.ps1
```
Or use the standard Windows Command Prompt (`cmd.exe`) and run:
```cmd
venv\Scripts\activate.bat
```

### Q3: Does this work on CPU or does it require a GPU?
- The system is optimized to run smoothly on **standard CPUs** with multi-threading optimizations, greedy decoding, and image downscaling guards.
- If an NVIDIA GPU with CUDA is detected, PyTorch will automatically utilize the GPU for faster inference.

---

## 📦 How to Create the ZIP File for Sharing

If you are packaging this project into a ZIP file to share with someone else, follow these guidelines:

### ✅ What to INCLUDE in the ZIP:
- `backend/` (all source code, models, routes, services, database schema)
- `frontend/` (HTML, CSS, JavaScript files)
- `run.py` (entry point script)
- `requirements.txt` (dependencies list)
- `README.md` (setup guide)
- `.env.example` (sample configuration)
- `uploads/` (empty folder or sample test image)

### ❌ What to EXCLUDE from the ZIP:
- **`venv/` (DO NOT INCLUDE)**: The virtual environment is 4+ GB in size and contains machine-specific paths and binaries. The recipient will generate their own clean virtual environment in 1 command (`python -m venv venv`).
- **`__pycache__/` and `*.pyc`**: Compiled Python bytecode files.
- **`.git/`**: Git revision history (if sharing just source code).
- **`.pytest_cache/`** (temporary test cache).

---

## 📄 License
MIT License. Developed with Google DeepMind Advanced Agentic AI.