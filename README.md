# Perplexity AI Chatbot

An AI-powered chatbot application inspired by Perplexity AI. It allows users to ask questions and receive intelligent, AI-generated responses through an interactive chat interface.

## 🚀 Live Demo

- **Frontend:** https://perplexity-frontend-5iaa.onrender.com
- **Backend:** https://perplexity-1-f2d0.onrender.com

## ✨ Features

- AI-powered question answering
- Interactive chat interface
- Real-time communication with backend APIs
- AI response generation using LLMs
- Chat history management
- Secure backend API integration
- Responsive user interface

## 🛠️ Tech Stack

### Frontend
- React.js
- JavaScript
- HTML5
- CSS3

### Backend
- Node.js
- Express.js
- MongoDB
- Mongoose

### AI Integration
- LangChain
- Google Generative AI
- Mistral AI

### Other Tools
- Git & GitHub
- Render
- Resend

## 📁 Project Structure

```text
Perplexity/
│
├── Backend/
│   ├── src/
│   │   ├── controllers/
│   │   ├── routes/
│   │   ├── models/
│   │   ├── services/
│   │   └── app.js
│   ├── package.json
│   └── .env
│
├── Frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
└── README.md
```

*Note: Adjust folder names according to your actual repository structure.*

## ⚙️ Installation & Setup

### 1. Clone Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd Perplexity
```

### 2. Backend Setup

```bash
cd Backend
npm install
```

Create a `.env` file:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
SECRET_KEY=your_secret_key
GOOGLE_API_KEY=your_google_api_key
MISTRAL_API_KEY=your_mistral_api_key
RESEND_API_KEY=your_resend_api_key
```

Start backend:

```bash
npm run dev
```

### 3. Frontend Setup

Open another terminal:

```bash
cd Frontend
npm install
npm run dev
```

## 🔐 Environment Variables

Never upload your `.env` file or expose API keys publicly.

Add `.env` to your `.gitignore` file.

## 🌐 Deployment

The application is deployed using Render.

- Frontend deployed separately.
- Backend deployed separately.
- MongoDB used for database storage.

## 👨‍💻 Developer

**Asmit Mishra**

- GitHub: [asmitmishra234](https://github.com/asmitmishra234)
- LinkedIn: [Asmit Mishra](https://www.linkedin.com/in/asmit-mishra-70b794342/)

## 📄 License

This project is developed for learning and educational purposes.
