# 🎙️ TransTalk: Automatic Speech Recognition & Analysis

TransTalk is an AI-powered **Automatic Speech Recognition (ASR)** system built with **Streamlit** and **Transformers**.  
It transcribes speech from **audio, video, or live microphone input**, detects **sentiment & emotion**, and translates into multiple languages.

---

## 🚀 Features
- 🎤 **Input Methods**
  - Upload Audio File (`.wav`, `.mp3`)
  - Upload Video File (`.mp4`, `.avi`)
  - Live Microphone Input (with Wake-Word Detection using **Porcupine**)
- 📝 **Speech-to-Text** transcription using **OpenAI Whisper**
- 😊 **Sentiment Analysis** (Positive / Negative / Neutral)
- 🎭 **Emotion Detection** (Joy, Anger, Sadness, Fear, Surprise)
- 🌍 **Multi-language Translation** with **Deep Translator**
- 🎬 **Emotion-based GIFs** for visualization
- ⬇️ **Downloadable Transcriptions & Translations**

---

## 🛠️ Tech Stack
- **Streamlit** – Web App Framework
- **OpenAI Whisper** – Speech Recognition
- **Transformers** – NLP Pipelines
- **Torchaudio** – Audio Processing
- **MoviePy** – Extract Audio from Video
- **Deep Translator** – Multi-language Translation
- **Porcupine** – Wake Word Detection
- **SpeechRecognition** – Microphone Input

---

## ⚡ Installation
Clone the repo:
```bash
git clone https://github.com/YOUR_USERNAME/TransTalk.git
cd TransTalk
```

Install dependencies:
```bash
pip install -r requirements.txt
```

Run the app:
```bash
streamlit run Transtalk.py
```
