# Pointly - AI-Summary Mobile App

Pointly is a full-stack mobile application that allows users to upload files, automatically extract text from them, and generate concise, context-aware summaries using Google's Gemini AI. 

The project consists of a high-performance Python backend API and a modern, native Android client.

---

## 🔗 Repository Links

* **Backend API:** [pointly-ai-summary-backend](https://github.com/dszyjka/pointly-ai-summary-backend)
* **Android Client:** [pointly-ai-summary-mobile](https://github.com/dszyjka/pointly-ai-summary-mobile)

---

## 🚀 Features

* **File Text Extraction:** Automated data pipeline to parse and extract text content from various file formats.
* **AI Summarization:** Integration with Gemini API to generate clean, relevant text summaries.
* **Asynchronous Backend:** Robust and fast REST API handling database operations and client requests.
* **Native Android Client:** Responsive UI with a seamless networking layer connected to the backend.

---

## 🛠 Tech Stack

### Backend
* **Language:** Python
* **Framework:** FastAPI (Asynchronous REST API)
* **Database:** SQLModel, SQLAlchemy
* **AI Integration:** `google-genai` SDK

### Android Client
* **Language:** Kotlin
* **UI Framework:** Jetpack Compose (Modern, declarative UI)
* **Networking:** Retrofit, OkHttp3
* **Serialization:** Gson

---

## 🏗 Architecture Overview

The application follows a client-server architecture:
1. **Android App (Frontend):** Handles user interactions, file selection, and displays summaries. It communicates with the backend via a type-safe networking layer built with **Retrofit**.
2. **FastAPI (Backend):** Receives requests from the mobile app, processes files through a custom data pipeline, communicates with the **Gemini API** for text summarization, and manages data persistence using **SQLModel**.

---

## 📝 Project Status
This project is currently **in progress**.
