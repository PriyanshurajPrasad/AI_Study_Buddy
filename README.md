# 🎓 AI Study Buddy

<p align="center">
  <img src="https://images.unsplash.com/photo-1434030216411-0b793f4b4173?auto=format&fit=crop&w=1600&q=85" alt="AI Study Buddy Banner" width="100%" />
</p>

<p align="center">
  <strong>An AI-Powered Learning Assistant for Smarter Studying</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=white" alt="React" />
  <img src="https://img.shields.io/badge/Node.js-Backend-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Express.js-API-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express" />
  <img src="https://img.shields.io/badge/MongoDB-Database-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/AI-Groq%20%7C%20Gemini-8E75B2?style=for-the-badge" alt="AI Integration" />
</p>

<p align="center">
  AI Study Buddy is a modern, full-stack learning platform designed to help students study smarter through AI-powered document summarization, interactive quizzes, personalized learning assistance, and progress tracking.
</p>

---

## 🌟 Key Features

### 🤖 1. AI Assistant & Document Summarizer
- **Smart Summarization:** Convert lengthy study materials into concise summaries and key takeaways.
- **Interactive AI Q&A:** Ask questions about study materials and receive context-aware answers.
- **Custom Learning Modes:** Understand complex concepts through Simple, Intermediate, and Advanced explanations.
- **AI-Powered Learning:** Get assistance with understanding topics and improving learning efficiency.

### 📝 2. Notes & Document Management
- **Rich Markdown Support:** Create, edit, organize, and view notes with Markdown rendering.
- **Document Upload:** Supports PDF, DOCX, and TXT study materials.
- **Document Processing:** Extract text from uploaded documents using PDF and Word processing libraries.
- **Bookmarks:** Save important study materials for quick access.
- **Organization:** Manage notes and learning resources efficiently.

### 🧠 3. Interactive Quiz Generator
- **AI-Generated Quizzes:** Generate multiple-choice questions from notes and study documents.
- **Timed Practice:** Attempt quizzes with a real-time countdown.
- **Instant Feedback:** Receive feedback and explanations after answering questions.
- **Performance Analysis:** Review scores, correct answers, and improvement areas.
- **Quiz History:** Access previous attempts and track learning progress.

### 📊 4. Learning Analytics & Progress Tracking
- **Personalized Dashboard:** View overall learning activity and study statistics.
- **Learning Streaks:** Track consistent study habits.
- **Study Hours:** Monitor total study time.
- **Subject-Wise Analytics:** Visualize performance across different subjects.
- **Progress Charts:** Interactive visualizations powered by Recharts.
- **Test History:** Review previous quiz attempts and performance trends.

### 🔐 5. Authentication & Personalization
- User registration and login.
- JWT-based authentication.
- Password hashing using bcrypt.
- Personalized user profiles.
- Customizable study goals and preferences.

---

## 🛠️ Tech Stack

### Frontend
| Technology | Purpose |
|---|---|
| React 18 | UI development |
| Vite | Frontend build tool |
| Tailwind CSS | Styling and responsive layouts |
| Framer Motion | UI animations |
| Recharts | Analytics and charts |
| Lucide React | Icons |
| React Icons | Additional icons |
| React PDF | PDF document handling |
| React Markdown | Markdown rendering |
| Axios | API communication |

### Backend
| Technology | Purpose |
|---|---|
| Node.js | Backend runtime |
| Express.js | REST API development |
| MongoDB | Database |
| Mongoose | Database modeling |
| JWT | Authentication |
| bcryptjs | Password hashing |
| Multer | File uploads |
| pdf-parse | PDF text extraction |
| Mammoth | DOCX text extraction |
| Groq SDK | AI integration |
| Google Gemini API | AI integration |

---

## 🏗️ Project Architecture

AI Study Buddy follows a client-server architecture with a React frontend, Node.js backend, MongoDB database, and external AI services.

```text
                 STUDENT / USER
                       |
                       |
                React + Vite
                  FRONTEND
                       |
                       |
                 Axios API Calls
                       |
                       |
               Node.js + Express
                  BACKEND API
                       |
          +------------+------------+
          |            |            |
          |            |            |
      MongoDB       AI Services   File Processing
          |            |            |
       Mongoose    Groq / Gemini   PDF / DOCX
          |            |            |
          +------------+------------+
                       |
                       |
              Processed AI Results
                       |
                       |
              Frontend Dashboard
```

### Main Application Workflow

1. Users register or log in to access their learning dashboard.
2. Users create notes or upload study documents.
3. Uploaded documents are processed and their text is extracted.
4. AI services generate summaries and answer questions.
5. Users generate interactive quizzes from their study materials.
6. Quiz results and learning activity are stored.
7. The dashboard displays personalized learning analytics and progress.

---

## 📂 Project Structure

```text
AI_Summarizer/
│
├── backend/
│   ├── config/
│   │   └── Database connection
│   │
│   ├── controllers/
│   │   └── Request handlers
│   │
│   ├── middleware/
│   │   └── Authentication and error handling
│   │
│   ├── models/
│   │   └── Mongoose schemas
│   │
│   ├── routes/
│   │   └── API endpoint definitions
│   │
│   ├── services/
│   │   └── AI processing logic
│   │
│   ├── utils/
│   │   └── Helper utilities
│   │
│   └── server.js
│
├── frontend/
│   ├── src/
│   │   ├── api/
│   │   ├── components/
│   │   ├── context/
│   │   ├── layouts/
│   │   ├── pages/
│   │   └── services/
│   │
│   ├── index.html
│   ├── vite.config.js
│   └── tailwind.config.js
│
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed:

- Node.js 18 or higher
- npm or Yarn
- MongoDB

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd AI_Summarizer
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Install dependencies:

```bash
npm install
```

Start the backend development server:

```bash
npm run dev
```

The backend server runs on:

```text
http://localhost:5000
```

### 3. Frontend Setup

Open another terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the frontend development server:

```bash
npm run dev
```

Open the application in your browser:

```text
http://localhost:5173
```

---

## 🔗 API Endpoints Overview

| Module | Endpoint | Method | Description |
|---|---|---|---|
| Auth | `/api/auth/register` | POST | Register a new user |
| Auth | `/api/auth/login` | POST | Authenticate user |
| Profile | `/api/profile` | GET / PUT | Fetch or update profile |
| Notes | `/api/notes` | GET / POST | Fetch or create notes |
| Notes | `/api/notes/:id` | GET / PUT / DELETE | Manage individual notes |
| Bookmarks | `/api/bookmarks` | GET / POST | Manage bookmarks and study documents |
| Quizzes | `/api/quizzes` | GET / POST | List or generate quizzes |
| Quizzes | `/api/quizzes/:id/attempt` | POST | Submit quiz attempt |
| AI Hub | `/api/ai/summarize` | POST | Generate summaries |
| AI Hub | `/api/ai/ask` | POST | Ask AI questions |
| Progress | `/api/progress/stats` | GET | Retrieve learning statistics |

---

## 🖼️ Application Screenshots

Add screenshots of your actual application in a `screenshots` folder in the repository.

<p align="center">
  <img src="./screenshots/dashboard.png" alt="AI Study Buddy Dashboard" width="90%" />
  <br />
  <em>Dashboard – Learning analytics and progress overview</em>
</p>

<p align="center">
  <img src="./screenshots/ai-assistant.png" alt="AI Assistant" width="90%" />
  <br />
  <em>AI Assistant – Interactive learning and document summarization</em>
</p>

<p align="center">
  <img src="./screenshots/quiz.png" alt="Interactive Quiz" width="90%" />
  <br />
  <em>Quiz Generator – Interactive practice and performance analysis</em>
</p>

---

## 🎯 Use Cases

- **Students:** Understand complex topics and prepare for examinations.
- **Self-Learners:** Organize study materials and learn at their own pace.
- **Competitive Exam Aspirants:** Generate practice quizzes from study notes.
- **Educators:** Prepare summaries and practice questions from learning materials.
- **Professionals:** Quickly understand and summarize technical documents.

---

## 💡 Project Highlights

- Full-stack application built using the MERN stack.
- AI-powered document summarization and question answering.
- Multi-format document ingestion.
- Interactive quiz generation and evaluation.
- Personalized analytics and progress tracking.
- Responsive user interface.
- Modular backend architecture.

---

## 📜 License

This project is licensed under the ISC License. See the `LICENSE` file for details.

---

<p align="center">
  <strong>Built to make learning smarter, simpler, and more interactive. 🎓</strong>
</p>
