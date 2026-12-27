<div align="center">

# Alezz Aldumaini

**AI Engineer · Founder of [Suraya AI](https://aalezz.github.io/suraya-ai/) · Open to Opportunities**

[![Portfolio](https://img.shields.io/badge/🌐_Portfolio-aalezz.github.io-0a0a0a?style=for-the-badge)](https://aalezz.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/al-ezz-al-dumaini-718395312/)
[![Hugging Face](https://img.shields.io/badge/🤗_Hugging_Face-alezz12-FFD21E?style=for-the-badge)](https://huggingface.co/alezz12)
[![Email](https://img.shields.io/badge/Email-Contact_Me-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:alezz.aldumaini@gmail.com)

</div>

---

## 👤 About Me

I build AI systems for Arabic and English: document assistants that cite their sources, voice and multi-agent assistants, and computer vision tools. I measure them on data they have not seen and publish the numbers, including the ones that are not good yet.

```python
alezz = {
    "role"      : "AI Engineer & Founder",
    "project"   : "Suraya AI",
    "location"  : "Saudi Arabia 🇸🇦",
    "education" : ["Master's in AI & Robotics (in progress) — University of Jordan",
                   "B.Sc. AI Engineering — Bahçeşehir University, Istanbul"],
    "languages" : ["Arabic 🇸🇦", "English 🇬🇧", "Turkish 🇹🇷"],
    "focus"     : ["LLMs", "RAG", "Computer Vision", "Multi-Agent Systems", "Voice AI"],
    "status"    : "✅ Open to opportunities"
}
```

<div align="center">

| Project | Measured result | Try it |
|:--|:--|:--|
| [AI Knowledge Assistant](https://github.com/Aalezz/rag-knowledge-assistant) | Saudi Labor Law app: right article first for **81%** of 77 new test questions (ordinary search 49%) | [Live app](https://aalezz.github.io/demos/labor-law/) |
| [DentalDiagnosisAI](https://github.com/Aalezz/DentalDiagnosisAI) | **2.26 mm** mean landmark error on 100 unseen X-rays | [Live demo](https://aalezz.github.io/DentalDiagnosisAI/) |
| [VehicleDamageAI](https://github.com/Aalezz/VehicleDamageAI) | Severity right on **74%** of 248 test photos. Damaged parts: 0.455 mAP50 | [Live demo](https://aalezz.github.io/demos/car-damage/) |
| [Customer Churn](https://github.com/Aalezz/mlops-Customer-Churn-Prediction) | Expected 375 of 1,409 unseen customers to leave, **374 did** (ROC AUC 0.847) | [Live app](https://aalezz.github.io/demos/churn/) |
| [AspectSentimentAI](https://github.com/Aalezz/AspectSentimentAI-) | **0.691** macro F1 with RoBERTa on 568 held-out sentences (0.560 with the small model in the demo) | [Live demo](https://aalezz.github.io/demos/sentiment/) |

</div>

---

## ⚙️ Tech Stack

<div align="center">

**AI / ML & LLMs**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![HuggingFace](https://img.shields.io/badge/HuggingFace-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![YOLOv8](https://img.shields.io/badge/YOLOv8-00FFFF?style=flat-square&logoColor=black)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)

**Languages & Frameworks**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Gradio](https://img.shields.io/badge/Gradio-FF7C00?style=flat-square)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)

**Cloud & MLOps**

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
![Azure](https://img.shields.io/badge/Azure_ML-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

</div>

---

## 🔨 Featured Projects

### 📚 [AI Knowledge Assistant](https://github.com/Aalezz/rag-knowledge-assistant) — *Arabic RAG*
> Answers questions about your documents in Arabic or English and cites the page and article.
- Hybrid search with Arabic-aware BM25 and multilingual embeddings
- Conversation memory in Redis, token streaming, and a check for invented citations
- Tests, CI, Docker and Prometheus metrics
- [Run it free in Colab](https://colab.research.google.com/github/Aalezz/rag-knowledge-assistant/blob/main/colab.ipynb), with a local model and no API key

`Python` `FastAPI` `Claude API` `ChromaDB` `Redis` `React` `Docker`

---

### 🦷 [DentalDiagnosisAI](https://aalezz.github.io/DentalDiagnosisAI/) — *Computer Vision · Live demo*
> Finds 19 landmarks on an orthodontic X-ray and computes the standard measurements, entirely in the browser.
- Two-stage U-Net, exported to ONNX, so the X-ray never leaves the user's computer
- Flags the points it is unsure of. A research prototype, not a diagnostic device

`PyTorch` `U-Net` `ONNX` `JavaScript`

---

### 📈 [Customer Churn](https://github.com/Aalezz/mlops-Customer-Churn-Prediction) — *MLOps*
> Training, tracking, model registry, prediction API and drift check in one pipeline.

`scikit-learn` `MLflow` `FastAPI` `GitHub Actions`

---

### 🤖 [Suraya Research Team](https://github.com/Aalezz/suraya-research-team) — *Multi-Agent System*
> Scout searches the web and lists its sources, Analyst critiques the findings, and Writer produces the report, live in the browser.
- [Run it free in Colab](https://colab.research.google.com/github/Aalezz/suraya-research-team/blob/main/colab.ipynb), with a local model and no API key

`Python` `FastAPI` `Claude API` `Web search` `SSE`

---

### 🎙️ [Suraya Voice Agent](https://github.com/Aalezz/suraya-voice-agent) — *Voice AI*
> Listens, thinks and speaks in Arabic and English, with a wake word and memory across sessions.
- [Run it free in Colab](https://colab.research.google.com/github/Aalezz/suraya-voice-agent/blob/main/colab.ipynb), with typed messages, a local model and no API key

`Python` `Claude API` `Whisper` `ElevenLabs`

---

### Other Projects

| Project | Domain | Stack |
|---------|--------|-------|
| 🎓 [MentorX](https://github.com/Aalezz/MentorX), capstone, team of five | Study assistant that runs locally ([run it in Colab](https://colab.research.google.com/github/Aalezz/MentorX/blob/main/colab.ipynb)) | Python, Ollama, Gemma 3 |
| 🚗 [VehicleDamageAI](https://github.com/Aalezz/VehicleDamageAI) | Damage detection and repair cost web app | YOLOv8, ConvNeXt, ONNX, FastAPI |
| 🔧 [CodeT5 + LoRA](https://github.com/Aalezz/ine-Tuning-CodeT5-for-Python-Bug-Fixing-with-LoRA-and-Prompt-Tuning) | Python bug fixing | PyTorch, PEFT, CodeT5 |
| 💬 [AspectSentimentAI](https://github.com/Aalezz/AspectSentimentAI-) | Sentiment per aspect of a review | RoBERTa, scikit-learn, Gradio |

<div align="center">

[![All Projects](https://img.shields.io/badge/🐙_View_All_Projects_on_GitHub-181717?style=for-the-badge&logo=github)](https://github.com/Aalezz)

</div>

---

## 🎓 Education & Certifications

**B.Sc. Artificial Intelligence Engineering** · Bahçeşehir University, Istanbul *(2021 – 2026)*

<details>
<summary>📜 View Certifications</summary>

**AI & Machine Learning** — IBM: Deep Learning (PyTorch, Keras/TF), Neural Networks, ML with Python, AI Capstone · Alberta MII: Applied ML

**Generative AI & LLMs** — IBM: Foundation Models, GenAI Applications, Prompt Engineering, AI Ethics

**Cloud & MLOps** — Duke: MLOps (SageMaker & Azure ML), Cloud & APIs · Microsoft: Azure Cloud · Google: Microservices & Redis on GCP

**Data Science & Leadership** — IBM: Data Science Methodology · CU Boulder: Agile PM, Project Execution · TU/e: Ethics in Engineering

</details>

---

## 🤝 Let's Connect

<div align="center">

Open to **full-time AI engineering roles**, research collaborations, and startup partnerships.

[![Portfolio](https://img.shields.io/badge/🌐_Portfolio-Visit_Site-0a0a0a?style=for-the-badge)](https://aalezz.github.io/)
[![Email](https://img.shields.io/badge/📧_Email_Me-D14836?style=for-the-badge)](mailto:alezz.aldumaini@gmail.com)
[![LinkedIn](https://img.shields.io/badge/💼_LinkedIn-0077B5?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/al-ezz-al-dumaini-718395312/)
[![Suraya AI](https://img.shields.io/badge/🏢_Suraya_AI-6C63FF?style=for-the-badge)](https://aalezz.github.io/suraya-ai/)

*"If you're building something ambitious with AI — let's talk."*

</div>
