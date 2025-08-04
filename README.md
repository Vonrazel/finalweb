# Full Stack Application

A modern full-stack application built with React + Vite + Tailwind CSS for the frontend and Express.js for the backend.

## 🚀 Tech Stack

### Frontend
- **React 18** - Modern React with hooks
- **Vite** - Lightning fast build tool
- **Tailwind CSS** - Utility-first CSS framework
- **Axios** - HTTP client for API calls

### Backend
- **Express.js** - Fast, unopinionated web framework
- **CORS** - Cross-origin resource sharing
- **Helmet** - Security middleware
- **Morgan** - HTTP request logger

## 📁 Project Structure

```
service/
├── frontend/          # React + Vite frontend
│   ├── src/
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   ├── package.json
│   ├── vite.config.js
│   ├── tailwind.config.js
│   └── postcss.config.js
├── backend/           # Express.js backend
│   ├── server.js
│   └── package.json
├── package.json       # Root package.json
└── README.md
```

## 🛠️ Setup Instructions

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn

### Installation

1. **Install all dependencies:**
   ```bash
   npm run install:all
   ```

2. **Start both frontend and backend in development mode:**
   ```bash
   npm run dev
   ```

   This will start:
   - Frontend: http://localhost:3000
   - Backend: http://localhost:5000

### Individual Commands

**Frontend only:**
```bash
cd frontend
npm install
npm run dev
```

**Backend only:**
```bash
cd backend
npm install
npm run dev
```

## 🌐 API Endpoints

### Health Check
- `GET /api/health` - Check if backend is running

### Message API
- `POST /api/message` - Send a message to the backend
  - Body: `{ "message": "your message" }`

### Info
- `GET /api/info` - Get server information

## 🎨 Features

### Frontend
- Modern React with functional components and hooks
- Responsive design with Tailwind CSS
- Dark mode support
- Real-time backend status checking
- Form validation and loading states
- Beautiful gradient backgrounds and animations

### Backend
- RESTful API with Express.js
- CORS enabled for frontend communication
- Security headers with Helmet
- Request logging with Morgan
- Error handling middleware
- Health check endpoint

## 🔧 Development

### Frontend Development
- Hot module replacement with Vite
- Tailwind CSS for styling
- ESLint for code quality
- Proxy configuration for API calls

### Backend Development
- Nodemon for auto-restart on file changes
- Morgan for request logging
- Structured error handling
- Environment variable support

## 📦 Build and Deploy

### Build Frontend
```bash
npm run build
```

### Start Production Backend
```bash
npm start
```

## 🎯 Usage

1. Open http://localhost:3000 in your browser
2. The app will automatically check backend status
3. Use the form to send messages to the backend
4. View the response in the alert dialog

## 🔍 Troubleshooting

### Common Issues

1. **Port conflicts**: Make sure ports 3000 and 5000 are available
2. **CORS errors**: Backend is configured with CORS for localhost:3000
3. **Module not found**: Run `npm run install:all` to install all dependencies

### Logs
- Frontend logs appear in the browser console
- Backend logs appear in the terminal running the backend

## 📝 License

MIT License - feel free to use this project as a starting point for your own applications! 