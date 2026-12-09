# 🤖 Intelligent Bug Diagnosis Platform

With Fix Recommendation Assistance

[Vercel](https://ai-chatbot-ten-kappa-89.vercel.app/) ([image](https://camo.githubusercontent.com/10cbc56da98393f4afba4a8230ad49b1a7963a56c26ca0c3b66d3add71ace74a/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f46726f6e74656e642d56657263656c2d626c61636b3f6c6f676f3d76657263656c)) [Render](https://ai-chatbot-12bc.onrender.com/) ([image](https://camo.githubusercontent.com/6dff909ae56e033455e0b607f18feb5c55a3801261ecd4c15e3e18c690c6eb18/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f4261636b656e642d52656e6465722d3436453342373f6c6f676f3d72656e646572)) [React](https://camo.githubusercontent.com/d453a9b040b718ab3c9c53582eec0d14141831bee60b98b145dcf23dbfb7c64c/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f52656163742d3230323332413f6c6f676f3d7265616374) [Node.js](https://camo.githubusercontent.com/e5e00c365174eede0b60920502ab3eba5226b8458601678d6377201f3f4082a8/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f4e6f64652e6a732d3333393933333f6c6f676f3d6e6f6465) [Express](https://camo.githubusercontent.com/b508cfd00d0ac13a86bbdc2f78f869db4d376f7e05b8244a9b2918e2224c707b/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f457870726573732d3030303030303f6c6f676f3d65787072657373) [Gemini](https://camo.githubusercontent.com/0399a885574aa3bfcea860945384814e8faaad412c7a2fc32ad77ae935527e6c/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f47656d696e692d3432383546343f6c6f676f3d676f6f676c65)

A modern **AI-powered chatbot** built with **React**, **Tailwind CSS**, **Node.js**, and **Express.js**. The application provides a ChatGPT-style conversational interface where users can send messages and receive AI-generated responses using **Google Gemini 3.6 Flash**.

---

## 🌐 Live Demo

- **Frontend:** [https://ai-chatbot-ten-kappa-89.vercel.app](https://ai-chatbot-ten-kappa-89.vercel.app)
- **Backend:** [https://ai-chatbot-12bc.onrender.com](https://ai-chatbot-12bc.onrender.com)

---

## ✨ Features

- ChatGPT-style interface
- Real-time AI responses
- Streaming AI responses (ChatGPT-style typing)
- User and AI message bubbles
- Typing indicator animation
- Auto-scrolling chat
- Persistent chat history using localStorage
- Clear chat button
- Responsive design
- Backend API integration
- Error handling and graceful fallback support
- Prompt-engineered educational responses

---

## 🛠️ Tech Stack

### Frontend

- React + Vite
- Tailwind CSS

### Backend

- Node.js
- Express.js

### AI

- Google Gemini API (**Gemini 3.6 Flash**)

---

## 📁 Project Structure

```text
AI-Chatbot/
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── backend/
│   ├── server.js
│   └── package.json
│
├── .gitignore
└── README.md
```

---

## 🚀 Local Installation

### 1. Clone the repository

```bash
git clone https://github.com/Ayushverma-cyber/AI-Chatbot.git
cd AI-Chatbot
```

### 2. Frontend setup

```bash
cd frontend
npm install
npm run dev
```

Frontend runs on: [**http://localhost:5173**](http://localhost:5173)

### 3. Backend setup

Open a new terminal:

```bash
cd backend
npm install
node server.js
```

Backend runs on: [**http://localhost:5000**](http://localhost:5000)

---

## 🔑 Environment Variables

Create a file named **`backend/.env`** and add:

```env
GEMINI_API_KEY=your_api_key
PORT=5000
```

---

## ⚙️ How It Works

1. User enters a message in the React frontend.
2. The frontend sends the message to the Express backend (`/chat`).
3. The backend calls the **Gemini 3.6 Flash API**.
4. The AI response is returned to the frontend and displayed in the chat interface.

---

## 📚 Key Learnings

- React state management with hooks
- API integration using `fetch`
- Express REST API development
- Environment variable management
- Google Gemini API integration
- Responsive UI design with Tailwind CSS
- Error handling and graceful fallback implementation
- Full-stack deployment workflow

---

## 🚀 Deployment

This project is deployed using:

- **Frontend:** Vercel
- **Backend:** Render

---

## 🔮 Future Improvements

- Conversation history storage
- Markdown rendering
- Streaming responses
- Voice input support
- Dark / light theme toggle
- Authentication system
- Save chats to a database
- Export chats as PDF

---

## 👨‍💻 Author

**Vishal Kumar**

- GitHub: [https://github.com/vishu875](https://github.com/vishu875)
- LinkedIn: [https://www.linkedin.com/in/vishal-kumar-942628297/](https://www.linkedin.com/in/vishal-kumar-942628297/)

---

## 📄 License

This project is licensed under the MIT License.
