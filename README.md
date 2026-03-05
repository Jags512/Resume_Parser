Intelligent Resume Parser


🚀 Advanced ATS Resume Analyzer

An AI-powered Resume Analyzer that evaluates resumes against job descriptions using NLP, Transformer models, and semantic similarity scoring.

Built with Python, Streamlit, SpaCy, Transformers, Sentence-Transformers, and Docker.

📌 Features

📄 Resume Parsing (PDF, DOCX, TXT)

👤 Basic Information Extraction (Name, Email, Phone)

🛠 Skill Extraction

💼 Experience Level Classification

🎯 ATS Match Score (Semantic Similarity)

🔍 Named Entity Recognition (Transformer-based NER)

🐳 Dockerized Deployment

🌐 Deployable on Hugging Face Spaces

🧠 Tech Stack

Python

Streamlit

SpaCy (en_core_web_sm)

Hugging Face Transformers

Sentence-Transformers (MiniLM)

Scikit-learn

Torch (CPU)

Docker

📂 Project Structure
.
├── app.py
├── file_reader.py
├── extractor.py
├── ats_engine.py
├── requirements.txt
├── Dockerfile
└── README.md
⚙️ How It Works

Upload resume file

Extract text using pdfplumber/docx

Extract:

Name, Email, Phone (SpaCy + Regex)

Skills (Keyword Matching)

Calculate ATS Score using SentenceTransformer cosine similarity

Display structured analysis in Streamlit UI

🐳 Docker Deployment
1️⃣ Build Docker Image
docker build -t ats-analyzer .
2️⃣ Run Container
docker run -p 7860:7860 ats-analyzer

Open:

http://localhost:7860
🌍 Deploy on Hugging Face Spaces

Create New Space

Select Docker as SDK

Upload project files

Make sure:

Port = 7860

CPU Basic or higher

Deploy 🚀

Your app will be live at:

https://your-username-your-space-name.hf.space
📊 ATS Score Logic

The ATS score is calculated using:

SentenceTransformer all-MiniLM-L6-v2

Cosine Similarity

Scaled to percentage

score = cosine_similarity(resume_embedding, job_embedding) * 100

🔮 Future Improvements

Skill Gap Analysis

Resume Improvement Suggestions

ATS PDF Report Download

LLM-based Resume Feedback

Authentication System

Database Integration

Cloud Deployment (AWS/GCP)
