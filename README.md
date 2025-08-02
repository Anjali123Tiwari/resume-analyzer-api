# Resume Analyzer API

This project is an AI-powered backend service that analyzes resumes and extracts key insights using natural language processing and machine learning techniques.

## 🚀 Features
- Resume parsing (PDF, DOCX support)
- Skill and keyword extraction
- Match percentage calculation
- API endpoints using FastAPI

## 📦 Tech Stack
- **Python**
- **FastAPI**
- **PyTorch**
- **spaCy**
- **docx2txt / pdfplumber**

## 🔧 Setup Instructions

```bash
# Create virtual environment
python -m venv venv
source venv/Scripts/activate

# Install dependencies
pip install -r requirements.txt

# Run the app
uvicorn main:app --reload
