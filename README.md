# 🧠 AI Resume Analyzer (TF-IDF + Cosine Similarity)

This project analyzes a resume and compares it with a job description to calculate an **ATS (Applicant Tracking System) score** using Natural Language Processing (NLP).

---

## 📌 Project Overview

The Resume Analyzer evaluates how well a resume matches a given job description by:

* Extracting important keywords
* Measuring similarity between texts
* Calculating an ATS score

---

## 🛠 Tech Stack

* Python
* NLTK (Text preprocessing)
* Scikit-learn (TF-IDF, Cosine Similarity)

---

## 🚀 Features

* Analyze resume vs job description
* Calculate ATS score (%)
* Identify matching keywords
* Simple and beginner-friendly implementation

---

## 🧠 How It Works

1. Input resume text
2. Input job description
3. Preprocess text (lowercase, remove stopwords, tokenization)
4. Convert text → numerical vectors using TF-IDF
5. Calculate similarity using cosine similarity
6. Generate ATS score

---

## ⚙️ How to Run

```bash id="m5b3p2"
pip install nltk scikit-learn
python app.py
```

---

## 📊 Example

### Input:

* Resume: Python, Machine Learning, NLP
* Job Description: ML Engineer with Python, NLP

### Output:

* ATS Score: ~80%
* Matched Skills: python, machine, learning, nlp

---

## 📁 Project Structure

```id="qoz6x1"
resume-analyzer/
│── app.py
│── README.md
│── requirements.txt
```

---

## 📄 requirements.txt

```id="jyb6l3"
nltk
scikit-learn
```

---

## 📈 Key Concepts

* TF-IDF (Term Frequency - Inverse Document Frequency)
* Cosine Similarity
* Text Preprocessing (NLP)

---

## 🚀 Future Improvements

* Upload resume file (PDF/DOCX)
* Add skill extraction model
* Improve scoring algorithm
* Build Streamlit UI
* Integrate with Resume Builder

---

## 📌 Key Learnings

* NLP preprocessing techniques
* Feature extraction using TF-IDF
* Similarity measurement
* Real-world AI application

---

## ⭐ Author

**Shiva Kumar**
Aspiring AI/ML Engineer 🚀

---

## 💡 Note

This project uses a simple NLP-based approach and is intended for learning purposes. Accuracy can improve with larger datasets and advanced models.
