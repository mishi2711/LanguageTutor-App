# 🚀 AI-Powered Language Tutor (Streamlit + OpenAI)

A **full-stack AI-based language learning application** designed to improve **grammar, translation, speaking, and comprehension skills** through interactive exercises.

This project demonstrates the integration of **LLMs, speech processing, and real-time user interaction**, making it a strong portfolio project for **software engineering / AI-focused roles**.

---

## 💡 Key Highlights (For Recruiters)

* ✅ Built an **end-to-end AI application** using modern APIs
* ✅ Integrated **LLM-based evaluation system** for personalized feedback
* ✅ Implemented **speech-to-text pipeline** for speaking practice
* ✅ Designed a **multi-page Streamlit application** with session state management
* ✅ Focused on **user-centric learning experience with real-time feedback**

---

## 🧠 Features

### ✏️ Grammar Module

* Dynamically generates grammar exercises using AI
* Evaluates user responses with constructive feedback

---

### 🌍 Translation Module

* Generates Hindi sentences for translation
* Validates English translations using LLM
* Provides improvement suggestions on grammar and vocabulary

---

### 🖼️ Image Comprehension (IELTS-style)

* Displays random images
* Users describe the image verbally
* AI compares response with a model answer and evaluates fluency

---

### 🎤 Speech Processing

* Records user voice input
* Converts speech → text using AI
* Used for speaking assessment

---

## 🛠️ Tech Stack

| Category       | Technology                         |
| -------------- | ---------------------------------- |
| Frontend       | Streamlit                          |
| Backend        | Python                             |
| AI/ML          | OpenAI API (LLMs + Speech-to-Text) |
| Audio Handling | sounddevice, wave                  |
| Env Management | python-dotenv                      |

---

## 📁 Project Structure

```id="7m6op1"
LanguageTutor-main/
│
├── app.py                  # Main entry point (Home page)
├── pages/
│   ├── grammar_fun.py      # Grammar module
│   ├── translation.py      # Translation module
│   ├── image_comp.py       # Image + speech module
│
├── .env                    # API keys (ignored in Git)
├── .gitignore
├── requirements.txt
└── venv/
```

---

## ⚙️ Setup Guide (VS Code)

### 🔹 1. Open in VS Code

* Open folder: `LanguageTutor-main`
* Open terminal: **Ctrl + `**

---

### 🔹 2. Create Virtual Environment

```bash id="p0f5pn"
python -m venv venv
```

Activate:

```bash id="n9bs9s"
venv\Scripts\activate
```

---

### 🔹 3. Install Dependencies

```bash id="oel1x7"
pip install -r requirements.txt
```

---

### 🔹 4. Configure Environment Variables

Create a `.env` file in root:

```env id="98sby1"
OPENAI_API_KEY=your_api_key_here
```

👉 Add `.env` to `.gitignore`

---

### 🔹 5. Run the Application

```bash id="2p9m0h"
streamlit run app.py
```

---

## 🔐 Security Best Practices

* API keys stored securely using `.env`
* `.env` excluded from version control
* No hardcoded credentials in source code

---

## ⚠️ Known Limitations

* Local audio recording (`sounddevice`) works only on local machine
* For production, browser-based recording (`st.audio_input`) is recommended

---

## 🚀 Future Enhancements

* 🎯 Gamification (score, levels, streaks)
* 📊 User progress tracking dashboard
* 🎤 Browser-based audio recording
* 🌐 Deployment on Streamlit Cloud
* 🎨 Enhanced UI/UX

---

## 📌 Learning Outcomes

* Hands-on experience with **LLM APIs integration**
* Built **real-time interactive web app**
* Implemented **state management in Streamlit**
* Worked with **audio processing and NLP pipelines**

---

## 👩‍💻 Author

**Mishi Johri**

---

## ⭐ Note

This project showcases practical implementation of **AI + Web Development**, making it suitable for roles in:

* Software Development
* AI/ML Engineering
* Full Stack Development

---

👉 If you found this project interesting, consider giving it a ⭐ on GitHub!
