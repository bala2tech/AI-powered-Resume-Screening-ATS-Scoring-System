
# 🤖 AI-Powered Resume Screening & ATS Scoring System

This repository hosts a **smart resume analysis system** that leverages modern AI to match resumes with job descriptions.  
It computes an **ATS compatibility score** using semantic similarity (Sentence-Transformers), keyword skill matching, and LLM-powered insights.

## ✨ Features
- 📂 Upload resumes (PDF/DOCX)
- 💼 Paste or import job descriptions
- 🔍 Real-time ATS compatibility scoring
- 🧠 NLP-based skill extraction
- 📊 Gradio-powered interactive dashboard
- ⚡ Deployable directly from Google Colab or Hugging Face Spaces

## 🧠 Tech Stack
- **Python**  
- **Gradio** – Interactive UI  
- **Sentence-Transformers (MiniLM-L6)** – Semantic embeddings  
- **scikit-learn** – Cosine similarity for match scoring  
- **PyMuPDF / python-docx** – Resume text extraction

## 🚀 How to Run
```bash
pip install gradio sentence-transformers PyMuPDF python-docx scikit-learn
python app.py

