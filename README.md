# 🏥 AI Doctor Pro

### Your Intelligent AI-Powered Medical Assistance Platform

<p align="center">
  <strong>A Multimodal AI Medical Assistant with Voice, Vision, RAG-Based Reasoning, Intelligent Specialist Triage, and Doctor–Patient Interaction.</strong>
</p>

<p align="center">
  <a href="https://aidoctornew.vercel.app/">Live Demo</a> •
  <a href="https://github.com/ShivakumarSindolli/AI_doctor">GitHub Repository</a> •
  <a href="https://github.com/ShivakumarSindolli/AI_doctor/issues">Report Issues</a>
</p>

---

## 📌 Overview

**AI Doctor Pro** is a full-stack, multimodal AI-powered medical assistance platform designed to make preliminary healthcare guidance more accessible and interactive.

The platform combines Large Language Models (LLMs), medical image understanding, speech recognition, Retrieval-Augmented Generation (RAG), and intelligent specialist routing to provide structured responses based on patient symptoms and uploaded medical images.

Unlike a basic medical chatbot, AI Doctor Pro incorporates separate patient and doctor portals, consultation history, appointment booking, confidence scoring, and safety mechanisms.

The system supports both voice-based and text-based interaction, allowing patients to describe their symptoms naturally and receive AI-generated preliminary medical guidance.

## ✨ Key Features

### 🤖 1. Multimodal AI Consultation

- Text-based symptom descriptions.
- Voice-based symptom input.
- Medical image upload and analysis.
- Structured AI-generated consultation responses.
- Differential diagnosis generation.
- Multi-turn conversational context.

### 🧠 2. AI-Powered Medical Reasoning

- LLM-based medical response generation.
- Retrieval-Augmented Generation (RAG).
- Medical knowledge retrieval using vector embeddings.
- Context-aware response generation.
- Multi-factor diagnosis confidence scoring.

### 🩺 3. Intelligent Specialist Triage

Automatically identifies relevant medical specialties based on reported symptoms and available image findings.

Supported specialties include:

- General Medicine
- Cardiology
- Dermatology
- Neurology
- Orthopedics
- Gastroenterology
- Pulmonology
- Psychiatry
- Ophthalmology
- ENT
- Endocrinology
- Urology

### 🎙️ 4. Voice Interaction

- Speech-to-Text using Groq Whisper.
- Google Speech Recognition fallback.
- Text-to-Speech response generation.
- ElevenLabs integration.
- Google Text-to-Speech fallback.

### 🖼️ 5. Medical Image Analysis

Patients can upload medical images for AI-assisted visual analysis.

The vision pipeline uses Llama 4 Scout through Groq to extract structured findings and assist with medical categorization and specialist routing.

Supported image categories include:

- Skin conditions
- Wounds and injuries
- Radiology scans
- Eye-related conditions
- Other medical images

### 👨‍⚕️ 6. Doctor Portal

- Dedicated doctor authentication.
- Doctor profile management.
- Specialty and experience information.
- Appointment tracking.
- Incoming appointment visibility.
- Professional profile information management.

### 👤 7. Patient Portal

- Patient registration and authentication.
- AI-powered medical consultations.
- Consultation history tracking.
- Doctor discovery.
- Appointment booking.
- Patient profile and medical information management.

### 📅 8. Appointment Management

- Dynamic doctor directory.
- Specialist-based doctor discovery.
- Appointment scheduling.
- Patient-to-doctor appointment synchronization.
- Appointment status tracking.

### 🛡️ 9. Safety and Reliability

- Emergency symptom detection.
- Diagnosis confidence scoring.
- Medication and allergy conflict checks.
- Low-confidence response handling.
- Human-doctor escalation recommendations.
- Graceful fallback mechanisms for external AI services.

---

## 🏗️ System Architecture

AI Doctor Pro follows a modular full-stack architecture that separates user interaction, backend processing, AI services, and persistent storage.

```mermaid
flowchart TD
    A[Patient / Doctor] --> B[React Frontend]

    B --> C[Authentication & Role Management]
    C --> D[FastAPI Backend]

    D --> E[Consultation Pipeline]

    E --> F[Speech-to-Text]
    E --> G[Medical Vision Analysis]
    E --> H[Emergency Detection]

    F --> I[AI Triage Engine]
    G --> I
    H --> I

    I --> J[Specialist Routing]
    J --> K[RAG Knowledge Retrieval]

    K --> L[ChromaDB]
    K --> M[LLM Reasoning - Groq]

    M --> N[Confidence Scoring & Safety Checks]
    N --> O[Structured Consultation Response]

    O --> P[Text-to-Speech]
    O --> Q[Consultation History]

    D --> R[PostgreSQL / SQLite]
    D --> S[Appointment Management]

    S --> T[Doctor Portal]
```

## 🔬 AI Consultation Workflow

The consultation pipeline processes patient input through multiple stages to generate structured medical guidance.

1. **Input Collection:** Accepts patient symptoms through text, audio, and optional medical images.

2. **Speech Recognition:** Converts audio input into text using Groq Whisper, with a Google Speech Recognition fallback.

3. **Emergency Detection:** Checks for emergency indicators and prioritizes appropriate escalation.

4. **Vision Analysis:** Processes uploaded medical images using a vision-capable LLM.

5. **Intelligent Triage:** Analyzes symptoms and image findings to identify the relevant medical specialty and urgency.

6. **Knowledge Retrieval:** Retrieves relevant medical information using sentence embeddings and ChromaDB.

7. **LLM Reasoning:** Uses Groq-hosted Llama models to generate context-aware responses.

8. **Confidence Scoring:** Evaluates the generated diagnosis using multiple factors.

9. **Safety Validation:** Applies safety checks, including allergy and medication conflict considerations.

10. **Response Generation:** Produces structured consultation results and recommendations.

11. **Persistence:** Stores consultation information and maintains patient history.

12. **Audio Response:** Converts the generated response into speech when requested.

---

## 🛠️ Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React 18, Vite |
| UI Styling | CSS, Glassmorphism, Responsive Design |
| Routing | React Router |
| Backend | Python, FastAPI |
| API Server | Uvicorn |
| Database | PostgreSQL, SQLite |
| ORM | SQLAlchemy |
| Authentication | JWT, bcrypt |
| LLM Integration | Groq API |
| Language Model | Llama 3.3 70B |
| Vision Model | Llama 4 Scout 17B |
| Speech Recognition | Whisper large-v3 |
| Embeddings | Sentence Transformers |
| Vector Database | ChromaDB |
| Text-to-Speech | ElevenLabs, gTTS |
| Deployment | Vercel, Docker |

---

## 📂 Project Structure

```text
AI_doctor/
│
├── backend/
│   ├── agents/
│   │   ├── Triage and diagnosis agents
│   │   └── Specialist reasoning
│   │
│   ├── routers/
│   │   ├── Authentication
│   │   ├── Consultation
│   │   ├── Appointments
│   │   ├── Doctors
│   │   └── Patient management
│   │
│   ├── services/
│   │   ├── Speech recognition
│   │   ├── Vision analysis
│   │   ├── RAG service
│   │   ├── LLM integration
│   │   └── Text-to-speech
│   │
│   ├── data/
│   │   ├── Medical knowledge base
│   │   └── Vector database data
│   │
│   ├── main.py
│   ├── database.py
│   └── config.py
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── index.html
│   └── package.json
│
├── Dockerfile
├── requirements.txt
├── requirements_no_eleven.txt
├── run.py
├── migrate.py
└── README.md
```

---

## ⚙️ Installation and Setup

### Prerequisites

- Python 3.10+
- Node.js and npm
- Git
- Groq API key
- PostgreSQL (optional for local SQLite setup)

### 1. Clone the Repository

```bash
git clone https://github.com/ShivakumarSindolli/AI_doctor.git

cd AI_doctor
```

### 2. Set Up Python Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows**

```bash
venv\Scripts\activate
```

**Linux / macOS**

```bash
source venv/bin/activate
```

### 3. Install Backend Dependencies

For the standard installation:

```bash
pip install -r requirements.txt
```

For the alternative installation without the ElevenLabs dependency:

```bash
pip install -r requirements_no_eleven.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the project root.

Add your API credentials and database configuration according to the backend configuration.

Example:

```env
GROQ_API_KEY=your_groq_api_key
DATABASE_URL=your_database_connection_string
BACKEND_URL=http://127.0.0.1:8000
```

Use the actual configuration variable names required by `backend/config.py`. Do not commit your `.env` file or expose API credentials.

### 5. Install Frontend Dependencies

```bash
cd frontend

npm install
```

Return to the project root:

```bash
cd ..
```

### 6. Start the Application

The project includes a startup script that launches both services:

```bash
python run.py
```

This starts:

| Service | URL |
|---|---|
| React Frontend | http://127.0.0.1:7860 |
| FastAPI Backend | http://127.0.0.1:8000 |
| Swagger API Docs | http://127.0.0.1:8000/docs |
| ReDoc | http://127.0.0.1:8000/redoc |

---

## 🔌 API Overview

The backend exposes REST APIs through FastAPI.

| Module | Method | Endpoint | Purpose |
|---|---|---|---|
| Authentication | POST | `/auth/register` | User registration |
| Authentication | POST | `/auth/login` | User login |
| Doctors | GET | `/doctors/` | Retrieve doctors |
| Doctors | GET | `/doctors/me` | Doctor profile |
| Doctors | PUT | `/doctors/profile` | Update doctor profile |
| Appointments | POST | `/appointments/` | Book appointment |
| Appointments | GET | `/appointments/me` | Retrieve appointments |
| Consultation | Various | `/consult` | AI consultation |
| History | Various | `/history` | Consultation history
