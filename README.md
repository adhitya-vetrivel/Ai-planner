# 🧠 AI Planner

> An intelligent task planning and scheduling application powered by AI. Organize your work, prioritize tasks, generate actionable plans, and stay productive with minimal effort.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Status](https://img.shields.io/badge/status-Active-success)
![Version](https://img.shields.io/badge/version-1.0.0-orange)

---

## ✨ Features

- 🤖 AI-powered task planning
- 📅 Smart schedule generation
- 🎯 Priority-based task organization
- 📈 Productivity insights
- 📝 Project and task management
- ⏰ Deadline reminders
- 🔄 Automatic plan optimization
- 🌙 Dark & Light mode support
- 📱 Responsive design
- 🔒 Secure authentication

---

## 📸 Screenshots

> Add screenshots inside `/assets/screenshots`

| Dashboard | Planner |
|-----------|----------|
| ![](assets/screenshots/dashboard.png) | ![](assets/screenshots/planner.png) |

| Calendar | Analytics |
|-----------|------------|
| ![](assets/screenshots/calendar.png) | ![](assets/screenshots/analytics.png) |

---

## 🏗️ Tech Stack

### Frontend

- React
- TypeScript
- Tailwind CSS
- Vite

### Backend

- Node.js
- Express
- REST API

### Database

- PostgreSQL
- Prisma ORM

### AI

- OpenAI API
- LangChain (optional)

---

## 🚀 Getting Started

### Prerequisites

- Node.js 18+
- npm or pnpm
- PostgreSQL

### Installation

```bash
git clone https://github.com/yourusername/ai-planner.git

cd ai-planner

npm install
```

Create a `.env` file:

```env
DATABASE_URL=your_database_url
OPENAI_API_KEY=your_openai_api_key
JWT_SECRET=your_secret
```

Run the development server:

```bash
npm run dev
```

Backend:

```bash
npm run server
```

---

## 📂 Project Structure

```
ai-planner/
│
├── client/
│   ├── components/
│   ├── pages/
│   ├── hooks/
│   ├── services/
│   └── assets/
│
├── server/
│   ├── routes/
│   ├── controllers/
│   ├── middleware/
│   ├── services/
│   └── models/
│
├── prisma/
├── public/
├── docs/
└── README.md
```

---

## 🧠 AI Capabilities

The planner can:

- Convert goals into actionable tasks
- Generate daily schedules
- Prioritize work automatically
- Estimate task duration
- Break large projects into milestones
- Recommend focus sessions
- Suggest productivity improvements
- Adapt schedules based on workload
- Re-plan when deadlines change
- Summarize completed work

---

## 📋 Example Workflow

```text
User Goal
      │
      ▼
AI Analysis
      │
      ▼
Task Breakdown
      │
      ▼
Priority Assignment
      │
      ▼
Schedule Generation
      │
      ▼
Calendar Integration
      │
      ▼
Progress Tracking
```

---

## 📡 API Endpoints

| Method | Endpoint | Description |
|---------|----------|-------------|
| POST | `/api/auth/login` | Login |
| POST | `/api/auth/register` | Register |
| GET | `/api/tasks` | Get tasks |
| POST | `/api/tasks` | Create task |
| PUT | `/api/tasks/:id` | Update task |
| DELETE | `/api/tasks/:id` | Delete task |
| POST | `/api/ai/plan` | Generate AI plan |
| POST | `/api/ai/schedule` | Create schedule |

---

## ⚙️ Configuration

Environment variables:

```env
DATABASE_URL=
OPENAI_API_KEY=
JWT_SECRET=
PORT=5000
NODE_ENV=development
```

---

## 📈 Roadmap

- [x] User Authentication
- [x] Task Management
- [x] AI Planning
- [x] Daily Scheduler
- [x] Calendar View
- [ ] Google Calendar Sync
- [ ] Team Collaboration
- [ ] Notifications
- [ ] Mobile App
- [ ] Offline Mode

---

## 🧪 Running Tests

```bash
npm test
```

Coverage

```bash
npm run test:coverage
```

---

## 🚀 Deployment

Build

```bash
npm run build
```

Preview

```bash
npm run preview
```

Deploy using:

- Vercel
- Netlify
- Railway
- Render
- Docker

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch

```bash
git checkout -b feature/amazing-feature
```

3. Commit your changes

```bash
git commit -m "Add amazing feature"
```

4. Push

```bash
git push origin feature/amazing-feature
```

5. Open a Pull Request

---

## 📄 License

Distributed under the MIT License.

---

## 🙌 Acknowledgements

- OpenAI
- React
- Tailwind CSS
- Prisma
- Express
- PostgreSQL

---

## ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub!

---

Made with ❤️ using AI
