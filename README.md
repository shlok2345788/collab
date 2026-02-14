# CodeSync AI - Real-time Collaborative Code Editor with AI Integration

A modern, professional real-time collaborative code editor with AI-powered code assistance. Built with React, Node.js/Express, Socket.io, and Monaco Editor.

## 🌟 Features

### Core Features
- ✅ **Real-time Collaboration**: Multiple users can edit code simultaneously with instant sync
- ✅ **Monaco Editor**: Full-featured VS Code-like editor with syntax highlighting
- ✅ **Multiple Languages**: Support for 19+ programming languages
- ✅ **Firebase Authentication**: Google login integration
- ✅ **Room-based Sessions**: Create or join collaborative editing sessions via room ID
- ✅ **Auto-save**: Code automatically saved to localStorage
- ✅ **Dark Theme**: Professional VS Code-inspired dark theme

### AI Assistant Features
- 📖 **Explain Code**: Get detailed explanations of your code
- 🐛 **Fix Errors**: Identify and fix potential issues
- ⚡ **Optimize Code**: Get performance optimization suggestions
- 🔄 **Convert Languages**: Convert code between different programming languages

### Collaboration Features
- 👥 **Live Collaborator Indicator**: See how many users are in your room
- 🔴 **Connection Status**: Real-time connection status indicator
- 💾 **Auto-save with Persistence**: Code persists across sessions
- 🎯 **Room Management**: Easy room ID generation and management

## 📋 Supported Languages

JavaScript, TypeScript, Python, Java, C, C++, C#, Go, Rust, PHP, Ruby, Swift, Kotlin, HTML, CSS, JSON, XML, Markdown, SQL, Shell/Bash

## 🏗️ Architecture

```
CodeSync AI
├── Frontend (React + Vite)
│   ├── Components
│   │   ├── Login (Firebase Auth)
│   │   ├── Navbar (Controls & User Info)
│   │   ├── Editor (Monaco Editor)
│   │   ├── AIPanel (AI Assistant)
│   │   └── StatusBar (Connection Info)
│   └── Socket.io Client
├── Backend (Node.js + Express)
│   ├── Socket.io Server
│   ├── Real-time Code Sync
│   ├── Room Management
│   └── AI Integration Endpoints
└── Firebase
    └── Google Authentication
```

## 🚀 Getting Started

### Prerequisites

- Node.js 16+ (with npm or yarn)
- Firebase project (for authentication)
- Modern web browser

### Installation

1. **Clone or extract the project**
   ```bash
   cd code
   ```

2. **Install frontend dependencies**
   ```bash
   npm install
   ```

3. **Install backend dependencies**
   ```bash
   cd ../server
   npm install
   cd ..
   ```

## 🔐 Firebase Setup

### Step 1: Create Firebase Project

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Click "Add project"
3. Enter project name: `codesync-ai`
4. Enable "Google Analytics" (optional)
5. Click "Create project"

### Step 2: Set Up Google Authentication

1. In Firebase Console, go to **Authentication** > **Sign-in method**
2. Click **Google**
3. Enable it and set support email
4. Click **Save**

### Step 3: Get Your Firebase Credentials

1. Go to **Project Settings** (gear icon)
2. Under "Your apps", click "Web" (</> icon)
3. Copy the Firebase config object
4. Paste it into `src/firebaseConfig.js`:

```javascript
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "your-project.firebaseapp.com",
  projectId: "your-project-id",
  storageBucket: "your-project.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abcdef123456"
}
```

### Step 4: Configure Authorized Domains

1. In Firebase Console, go to **Authentication** > **Settings**
2. Under "Authorized domains", add:
   - `localhost`
   - Your production domain (when deploying)

## 🏃 Running the Application

### Terminal 1: Frontend (Development Server)

```bash
cd code
npm run dev
```

This starts the Vite dev server at `http://localhost:5173`

### Terminal 2: Backend (Node.js Server)

```bash
cd server
npm start
# or for development with auto-reload:
npm run dev
```

This starts the Socket.io server at `http://localhost:5000`

## 💻 Usage

### Starting a Session

1. Open `http://localhost:5173` in your browser
2. Click "Continue with Google" to sign in
3. Enter a **Room ID** (or click "Generate" for a random one)
4. The room ID can be shared with collaborators to work together
5. Start coding!

### Collaborating

1. Share your Room ID with others
2. They enter the same Room ID on their client
3. Code changes sync in real-time across all clients
4. See the collaborator count in the status bar

### Using the AI Assistant

1. Write or paste code in the editor
2. Choose an action from the AI panel:
   - **Explain**: Get code explanation
   - **Fix Errors**: Identify issues
   - **Optimize**: Performance suggestions
   - **Convert**: Change code to another language
3. AI responses appear in the right panel

## 🛠️ Integrating Real AI Services

The current implementation provides placeholder AI responses. To integrate real AI services:

### Option 1: OpenAI API

1. Get API key from [OpenAI](https://platform.openai.com/api-keys)
2. Add to `server/.env`:
   ```
   OPENAI_API_KEY=sk-...
   ```
3. Update `server/server.js` AI handler:
   ```javascript
   import OpenAI from 'openai'
   
   const openai = new OpenAI({
     apiKey: process.env.OPENAI_API_KEY
   })
   ```

### Option 2: Anthropic Claude API

1. Get API key from [Anthropic](https://console.anthropic.com/)
2. Add to `server/.env`
3. Update AI handler in `server/server.js`

### Option 3: Google Gemini API

Similar process with Google's API credentials

## 📁 Project Structure

```
code/                          # Frontend
├── src/
│   ├── components/
│   │   ├── Login.jsx
│   │   ├── Navbar.jsx
│   │   ├── Editor.jsx
│   │   ├── AIPanel.jsx
│   │   ├── StatusBar.jsx
│   │   └── *.css
│   ├── firebaseConfig.js
│   ├── App.jsx
│   ├── main.jsx
│   ├── index.css
│   └── App.css
├── public/
├── package.json
├── vite.config.js
└── index.html

server/                        # Backend
├── server.js                 # Main server file
├── package.json
├── .env.example
└── .env                      # Your actual env (create from .env.example)
```

## ⚙️ Configuration

### Frontend Configuration

Edit `src/App.jsx` to change:
- Socket.io server URL: `const SOCKET_SERVER = 'http://localhost:5000'`
- Default language: Initial code editor language

### Backend Configuration

Create `server/.env` with:
```
PORT=5000
NODE_ENV=development
ALLOWED_ORIGINS=http://localhost:5173
```

## 🔗 API Endpoints

### REST Endpoints

- `GET /health` - Server health check
- `POST /api/ai` - AI code assistance
  - Request body: `{ code, language, action }`
  - Response: `{ response }`

### Socket.io Events

**Client → Server:**
- `code-change` - Send code updates
- `language-change` - Update language

**Server → Client:**
- `code-update` - Receive code from others
- `language-change` - Receive language change
- `collaborators-update` - User count changed
- `user-joined` - New user joined
- `user-left` - User disconnected

## 🎨 Customization

### Change Theme Colors

Edit CSS files for custom colors:
- `src/App.css` - Global styles
- `src/components/*.css` - Component styles

Main colors:
- Background: `#1e1e1e` (Dark)
- Accent: `#0098ff` (Blue)
- Text: `#d4d4d4` (Light Gray)

### Modify Editor Settings

In `src/components/Editor.jsx`, edit the `monaco.editor.create()` options:
- Font size, font family
- Tab size
- Line numbers, minimap
- Word wrap settings

## 🚨 Troubleshooting

### Backend not connecting

```bash
# Check if backend is running
curl http://localhost:5000/health

# Should return: {"status":"Server is running"}
```

### Firebase login not working

1. Verify Firebase config in `src/firebaseConfig.js`
2. Check Firebase Console > Authentication > Settings
3. Ensure `localhost` is in Authorized domains

### Code not syncing in real-time

1. Verify both clients are in the same Room ID
2. Check browser console for Socket.io errors
3. Ensure backend is running on port 5000

### Monaco Editor not loading

1. Check browser console for import errors
2. Verify `monaco-editor` package is installed: `npm list monaco-editor`
3. Clear node_modules and reinstall: `npm install`

## 📦 Building for Production

### Frontend Build

```bash
cd code
npm run build
# Creates dist/ folder with optimized build
```

### Backend Deployment

Set up environment variables and deploy to:
- Heroku
- Railway
- DigitalOcean
- AWS/Google Cloud
- Vercel (for serverless)

## 📝 Environment Setup Summary

### Local Development
```bash
# Frontend: http://localhost:5173
# Backend: http://localhost:5000
# Firebase: Setup required
```

### Production Deployment
```bash
# Update SOCKET_SERVER in src/App.jsx
# Update CORS origins in server/server.js
# Add production Firebase credentials
```

## 🔐 Security Considerations

1. **API Keys**: Never commit `.env` files to git
2. **Firebase Security Rules**: Set up proper Firestore rules
3. **CORS**: Configure allowed origins in server
4. **Input Validation**: Sanitize code input before processing
5. **Rate Limiting**: Add rate limiting to AI endpoints

## 📚 Additional Resources

- [Firebase Documentation](https://firebase.google.com/docs)
- [Socket.io Documentation](https://socket.io/docs/)
- [Monaco Editor Guide](https://github.com/Microsoft/monaco-editor)
- [React Documentation](https://react.dev)
- [Express Documentation](https://expressjs.com)

## 🤝 Contributing

To improve CodeSync AI:

1. Fork the project
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

MIT License - feel free to use this project for personal or commercial purposes

## 🎯 Future Enhancements

Potential features for future versions:
- Database integration for code persistence
- User profiles and history
- Custom themes
- Code snippets library
- Integrated terminal
- Code version control (Git integration)
- Advanced AI features with real API integration
- Mobile app support
- Offline mode
- Plugin system

## 💬 Support

If you encounter issues:
1. Check the troubleshooting section
2. Review Firebase and Socket.io documentation
3. Check browser console for error messages
4. Ensure all ports are available and not blocked

---

**Happy Coding! 🚀** Feel free to customize and extend CodeSync AI for your needs!
#   c o l l a b  
 