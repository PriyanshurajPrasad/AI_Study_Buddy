# AI Study Buddy 🎓⚡

> **AI Study Buddy** is a modern, full-stack, AI-powered learning assistant and document summarizer designed to help students and learners study smarter, track their progress, generate quizzes, and summarize complex study materials.

---

## 🌟 Key Features

### 🤖 1. AI Assistant & Document Summarizer
- **Smart Summarization:** Upload or paste study material to receive concise summaries, key takeaways, and bulleted concepts.
- **Interactive AI Q&A:** Ask questions about uploaded notes or documents and receive instant context-aware explanations.
- **Custom Learning Modes:** Request explanations at various complexity levels (e.g., Simple / ELI5, Intermediate, Advanced).

### 📝 2. Notes & Document Management
- **Rich Markdown Support:** Create, edit, organize, and view notes with dynamic rendering.
- **Document Ingestion:** Support for PDF (`.pdf`), Word (`.docx`), and text (`.txt`) documents with text extraction using `pdf-parse` and `mammoth`.
- **Bookmarks & Saved Materials:** Save important study documents with tagging, search, and quick access.

### 🧠 3. Interactive Quiz & Practice Generator
- **AI-Generated Quizzes:** Automatically turn notes and study documents into interactive multiple-choice quizzes.
- **Timed Practice Sessions:** Take quizzes with real-time timers and dynamic feedback.
- **Comprehensive Score Analysis:** Detailed quiz result breakdowns, answer explanations, and performance metrics.

### 📊 4. Learning Analytics & Progress Tracking
- **Interactive Dashboards:** Track learning streaks, total study hours, completed quizzes, and overall mastery.
- **Subject-Wise Analytics:** Visual performance charts powered by `Recharts` to highlight strengths and areas for improvement.
- **Test History:** Full log of past quiz attempts and historical improvement trends.

### 🔐 5. Security & Personalization
- **User Authentication:** Secure signup and login using JWT (JSON Web Tokens) and bcrypt password hashing.
- **Profile & Preferences:** Customize user profiles, study goals, and interface preferences.

---

## 🛠️ Tech Stack

### Frontend
- **Framework:** [React 18](https://react.dev/) + [Vite](https://vitejs.dev/)
- **Styling:** [Tailwind CSS](https://tailwindcss.com/) + [Framer Motion](https://www.framer.com/motion/) (Smooth UI Animations)
- **Charts & Visualization:** [Recharts](https://recharts.org/)
- **Icons:** [Lucide React](https://lucide.dev/) + React Icons
- **Document Processing:** `react-pdf`, `react-markdown`

### Backend
- **Runtime:** [Node.js](https://nodejs.org/) + [Express.js](https://expressjs.com/)
- **Database:** [MongoDB](https://www.mongodb.com/) with [Mongoose ORM](https://mongoosejs.com/)
- **Authentication:** JWT (JSON Web Tokens) + `bcryptjs`
- **File Uploads & Parsing:** `multer`, `pdf-parse`, `mammoth`
- **AI Integrations:** Groq SDK (`groq-sdk`) & Google Gemini API

---

## 📂 Project Architecture

```
AI_Summarizer/
├── backend/                  # Node.js + Express API Server
│   ├── config/               # Database connection setup
│   ├── controllers/          # Request handlers for auth, notes, quizzes, AI, etc.
│   ├── middleware/           # Auth validation, upload handler, error handling
│   ├── models/               # Mongoose schemas (User, Note, Quiz, Bookmark, etc.)
│   ├── routes/               # API endpoint definitions
│   ├── services/             # AI processing logic (Groq / Gemini)
│   ├── utils/                # Helper utilities & port detection scripts
│   ├── server.js             # Main server entrance script
│   └── .env.example          # Environment variables template
├── frontend/                 # React + Vite Client
│   ├── src/
│   │   ├── api/              # Axios HTTP client configuration
│   │   ├── components/       # Reusable UI components (Navbar, Modals, Cards, etc.)
│   │   ├── context/          # React Context (AuthContext, ThemeContext)
│   │   ├── layouts/          # Dashboard & Main page layouts
│   │   ├── pages/            # View components (Dashboard, Notes, Quiz, AI Assistant, etc.)
│   │   └── services/         # API service wrappers
│   ├── index.html            # HTML entry point
│   ├── vite.config.js        # Vite bundler setup
│   └── tailwind.config.js    # Tailwind styling configuration
└── README.md                 # Project documentation
```

---

## 🚀 Getting Started

### Prerequisites
Make sure you have the following installed on your machine:
- **Node.js** (v18.x or higher)
- **npm** or **yarn**
- **MongoDB** (Local instance or MongoDB Atlas cluster connection string)
- **API Keys** for Groq API and/or Google Gemini API

---

### 1. Backend Setup

1. Navigate to the `backend` directory:
   ```bash
   cd backend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a `.env` file based on `.env.example`:
   ```bash
   cp .env.example .env
   ```

4. Fill in your configuration values in `.env`:
   ```env
   PORT=5000
   NODE_ENV=development
   MONGODB_URI=mongodb://localhost:27017/ai-study-buddy
   JWT_SECRET=your_jwt_secret_key_here
   JWT_EXPIRE=7d
   GROQ_API_KEY=your_groq_api_key
   GEMINI_API_KEY=your_gemini_api_key
   ```

5. Start the backend development server:
   ```bash
   npm run dev
   ```
   The backend server will run on `http://localhost:5000` (or automatically fall back to an available port if 5000 is occupied).

---

### 2. Frontend Setup

1. Open a new terminal and navigate to the `frontend` directory:
   ```bash
   cd frontend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a `.env` file based on `.env.example` if needed:
   ```env
   VITE_API_URL=http://localhost:5000/api
   ```

4. Start the frontend development server:
   ```bash
   npm run dev
   ```

5. Open your browser and navigate to:
   ```
   http://localhost:5173
   ```

---

## 🔗 API Endpoints Overview

| Module | Endpoint | Method | Description |
| :--- | :--- | :--- | :--- |
| **Auth** | `/api/auth/register` | `POST` | Register a new user account |
| | `/api/auth/login` | `POST` | Authenticate user & receive JWT token |
| **Profile** | `/api/profile` | `GET` / `PUT` | Fetch or update user profile |
| **Notes** | `/api/notes` | `GET` / `POST` | Fetch all user notes or create a new note |
| | `/api/notes/:id` | `GET` / `PUT` / `DELETE` | Operations on a specific note |
| **Bookmarks**| `/api/bookmarks` | `GET` / `POST` | View bookmarks or upload study documents |
| **Quizzes** | `/api/quizzes` | `GET` / `POST` | List quizzes or generate new quiz |
| | `/api/quizzes/:id/attempt` | `POST` | Submit a quiz attempt & score results |
| **AI Hub** | `/api/ai/summarize` | `POST` | Generate document/text summary |
| | `/api/ai/ask` | `POST` | Ask AI assistant questions |
| **Progress** | `/api/progress/stats` | `GET` | Retrieve overall user study statistics |

---

## 📜 License

This project is open-source and available under the [ISC License](LICENSE).
