🤖 Gemini AI Chatbot

A simple yet powerful AI Chatbot web application built using Node.js, Express, and Google Gemini API.
The chatbot provides an interactive frontend interface with a typing indicator, chat history, and a clear chat option.

🚀 Features

AI-powered responses using Google Gemini API.

Modern chat UI with typing indicator and animations.

Persistent chat history for contextual conversations.

Clear chat button to reset the conversation.

Responsive design (works on desktop & mobile).

🛠️ Tech Stack

Frontend: HTML, CSS, JavaScript (Vanilla JS)

Backend: Node.js, Express.js

AI Model: Google Generative AI (Gemini)

Environment Management: dotenv

📂 Project Structure
.
├── index.html        # Main frontend page
├── styles.css        # Chatbot UI styling
├── script.js         # Chatbot frontend logic
├── server.js         # Express backend server
├── package.json      # Project dependencies
├── package-lock.json # Dependency lock file
├── .env              # Environment variables (API Key, Port)

⚙️ Setup & Installation
1. Clone the repository
git clone https://github.com/your-username/chatbot.git
cd chatbot

2. Install dependencies
npm install

3. Configure environment variables

Create a .env file in the root directory:

GEMINI_API_KEY=your_google_gemini_api_key
PORT=3000


⚠️ Do not share your API key publicly.

4. Run the server
node server.js


Server will start at:
👉 http://localhost:3000

📡 API Endpoints
POST /api/chat

Send a message to the chatbot.
Request Body:

{
  "message": "Hello!",
  "history": []
}


Response:

{
  "success": true,
  "response": "Hi! How can I assist you today?",
  "history": [...]
}

GET /api/health

Health check endpoint.
Response:

{
  "status": "OK",
  "message": "Gemini Chatbot API is running"
}
