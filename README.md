# HireSense AI – AI-Powered Placement Preparation Platform

HireSense AI is a placement preparation platform designed to help students prepare for technical interviews, improve their resumes, analyze job descriptions, practice coding, enhance communication skills, and follow structured career-learning roadmaps.

## 🚀 Project Overview

The platform brings multiple placement preparation features together in one interface, helping students organize and track their career preparation.

## ✨ Key Features

- **Dashboard:** Centralized placement preparation overview.
- **Resume Analyzer:** Resume-related analysis and improvement interface.
- **Job Description Analyzer:** Job role and skill-matching interface.
- **Mock Interview:** Interview preparation interface.
- **Coding Practice:** Coding challenge interface.
- **Communication Practice:** Communication skill development interface.
- **AI Chat:** Chat-based assistance interface.
- **Learning Roadmap:** Structured learning and preparation plans.
- **Analytics:** Progress and performance visualization.
- **Authentication UI:** Login and registration pages.

## 🛠️ Technology Stack

### Frontend
- React 19
- TypeScript
- Vite
- Tailwind CSS
- React Router
- Zustand
- Recharts
- Framer Motion
- Axios
- Lucide React

### Backend
- Node.js
- Express.js 5
- TypeScript
- PostgreSQL (`pg`)
- JSON Web Token (JWT) dependency
- bcryptjs
- Google Generative AI SDK dependency

### Database
- PostgreSQL
- SQL database migration
- User profiles
- Resume records
- Job descriptions
- Interview records
- Skill gaps
- Learning roadmaps
- Coding problems
- Progress tracking

## 📁 Project Structure

```text
HireSense-AI/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   │   └── layout/
│   │   ├── lib/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── stores/
│   │   ├── types/
│   │   ├── App.tsx
│   │   ├── main.tsx
│   │   └── index.css
│   ├── package.json
│   └── vite.config.ts
│
├── backend/
│   ├── src/
│   │   ├── middleware/
│   │   ├── routes/
│   │   ├── utils/
│   │   └── index.ts
│   └── package.json
│
├── database/
│   └── migrations/
│       └── 001_initial_schema.sql
│
├── implementation_plan HIRESENSE
├── project_report HIRE SENSE
└── README.md
```

## ⚙️ Installation and Setup

### Prerequisites

- Node.js
- npm
- PostgreSQL (for database integration)

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd Hiresense-AI-2-main
```

### 2. Install Frontend Dependencies

```bash
cd frontend
npm install
```

### 3. Start the Frontend

```bash
npm run dev
```

### 4. Install Backend Dependencies

Open another terminal:

```bash
cd backend
npm install
```

### 5. Configure Backend Environment

Create a `.env` file inside the backend directory:

```env
PORT=5000
DATABASE_URL=postgresql://postgres:YOUR_PASSWORD@localhost:5432/hiresense
```

Replace `YOUR_PASSWORD` with your PostgreSQL password.

### 6. Start the Backend

```bash
npm run dev
```

## 🗄️ Database Setup

Create a PostgreSQL database named:

```sql
CREATE DATABASE hiresense;
```

Run the migration file:

```text
database/migrations/001_initial_schema.sql
```

## 🎯 Project Objective

The main objective of HireSense AI is to make placement preparation more organized and accessible by bringing resume preparation, job analysis, interview practice, coding, communication development, and career planning into a unified platform.

## 🔮 Future Enhancements

- Complete AI-powered resume analysis.
- Advanced job-description matching.
- Personalized interview feedback.
- Real-time coding evaluation.
- AI-generated learning roadmaps.
- Secure user authentication.
- Persistent student progress tracking.
- Advanced placement analytics.

## 📌 Project Status

HireSense AI is under development. Some backend routes and authentication endpoints currently use placeholder/mock responses. Full database integration and end-to-end AI functionality require further implementation.

## 👨‍💻 Author

**HireSense AI Project Team**

---

**HireSense AI – Prepare Smarter. Practice Better. Get Placement Ready.**
