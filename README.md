# 🤖 Gen-AI Projects Collection

A collection of AI-powered chatbot applications built with Google's Gemini AI API. This repository contains two specialized chatbots designed for different domains: Data Structures & Algorithms tutoring and Startup consulting.

## 🚀 Projects Overview

### 1. DSA AI Instructor 🤓
**Location:** `dsa ai instructor chatbot/`

A specialized AI tutor focused exclusively on Data Structures and Algorithms. Built with a sleek dark theme interface, this chatbot provides explanations, code examples, and solutions for DSA-related queries.

**Features:**
- 🎯 **Domain-specific expertise** - Only responds to DSA-related questions
- 💾 **Chat history persistence** - Saves conversation history in localStorage
- 🎨 **Modern dark UI** - Cyberpunk-inspired design with smooth animations
- 📱 **Responsive design** - Works seamlessly on desktop and mobile
- ⚡ **Real-time responses** - Powered by Google Gemini 2.5 Flash

**Tech Stack:**
- Frontend: HTML5, CSS3, JavaScript (ES6+)
- Backend: Node.js API endpoint
- AI: Google Gemini 2.5 Flash
- Storage: LocalStorage for chat persistence

### 2. Udyam Catalyst 🚀
**Location:** `udyam catolyst chatbot/`

An AI startup co-pilot designed specifically for Indian entrepreneurs. Provides business strategy, market analysis, and startup guidance with a focus on the Indian market ecosystem.

**Features:**
- 🏢 **Startup-focused AI** - Specialized in business strategy and entrepreneurship
- 📊 **SWOT Analysis** - Generates detailed business analysis
- 💼 **Business Model Canvas** - Creates structured business frameworks
- 🎯 **Indian market context** - Tailored for Indian startup ecosystem
- 💬 **Conversational interface** - WhatsApp-like chat experience
- 🔄 **Session continuity** - Maintains conversation context

**Tech Stack:**
- Frontend: HTML5, CSS3, JavaScript (ES6+)
- Backend: Node.js with Express
- AI: Google Gemini 2.0 Flash
- Dependencies: Express, CORS, Body-parser, Dotenv

## 🛠️ Setup Instructions

### Prerequisites
- Node.js (v14 or higher)
- Google AI API Key (Gemini)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd gen-ai-projects
   ```

2. **Get your Google AI API Key**
   - Visit [Google AI Studio](https://aistudio.google.com/)
   - Create a new project
   - Generate an API key for Gemini

3. **Setup DSA AI Instructor**
   ```bash
   cd "dsa ai instructor chatbot"
   npm install
   ```
   
   Create a `.env` file in the project root:
   ```
   GOOGLE_API_KEY=your_api_key_here
   ```

4. **Setup Udyam Catalyst**
   ```bash
   cd "udyam catolyst chatbot"
   npm install
   ```
   
   Create a `.env` file in the project root:
   ```
   GOOGLE_API_KEY=your_api_key_here
   ```

### Running the Applications

**For DSA AI Instructor:**
```bash
cd "dsa ai instructor chatbot"
# Start your preferred web server (e.g., Live Server, Python HTTP server, or deploy to Vercel/Netlify)
```

**For Udyam Catalyst:**
```bash
cd "udyam catolyst chatbot"
node api/chat.js
# Then open index.html in your browser
```

## 📁 Project Structure

```
gen-ai-projects/
├── dsa ai instructor chatbot/
│   ├── api/
│   │   └── generate.js          # DSA API endpoint
│   ├── index.html               # DSA chat interface
│   ├── package.json             # DSA dependencies
│   └── package-lock.json
├── udyam catolyst chatbot/
│   ├── api/
│   │   └── chat.js              # Startup chat API
│   ├── index.html               # Startup chat interface
│   ├── package.json             # Startup dependencies
│   └── package-lock.json
└── README.md                    # This file
```

## 🎯 Key Features Comparison

| Feature | DSA AI Instructor | Udyam Catalyst |
|---------|------------------|----------------|
| **AI Model** | Gemini 2.5 Flash | Gemini 2.0 Flash |
| **Domain Focus** | Data Structures & Algorithms | Startup & Business Strategy |
| **UI Style** | Dark cyberpunk theme | Modern chat interface |
| **Chat History** | ✅ LocalStorage | ✅ LocalStorage |
| **Response Style** | Educational, sometimes strict | Encouraging, professional |
| **Market Focus** | Global | Indian startup ecosystem |

## 🔧 API Endpoints

### DSA AI Instructor
- **POST** `/api/generate`
  - **Body:** `{ "prompt": "your DSA question" }`
  - **Response:** AI-generated DSA explanation

### Udyam Catalyst
- **POST** `/api/chat`
  - **Body:** `{ "message": "your startup question" }`
  - **Response:** `{ "reply": "AI startup advice" }`

## 🎨 UI/UX Highlights

### DSA AI Instructor
- **Color Scheme:** Dark theme with cyan/pink accents
- **Typography:** Roboto Mono for code-like feel
- **Animations:** Smooth fade-in effects and hover transitions
- **Layout:** Single-page application with persistent chat history

### Udyam Catalyst
- **Color Scheme:** Blue gradient with professional styling
- **Typography:** Poppins font for modern business feel
- **Animations:** Typing indicators and message animations
- **Layout:** WhatsApp-inspired chat interface

## 🚀 Deployment Options

### Vercel (Recommended)
1. Connect your GitHub repository to Vercel
2. Set environment variables in Vercel dashboard
3. Deploy each project as separate Vercel apps

### Netlify
1. Connect repository to Netlify
2. Configure build settings for static sites
3. Set environment variables in Netlify dashboard

### Traditional Hosting
- Upload files to your web server
- Configure server-side API endpoints
- Ensure environment variables are properly set

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the ISC License - see the individual `package.json` files for details.

## 👨‍💻 Author

**Pratik** - *Initial work* - [Your GitHub Profile]

## 🙏 Acknowledgments

- Google AI for providing the Gemini API
- The open-source community for inspiration and tools
- All contributors who help improve these projects

---

**Note:** Make sure to keep your Google AI API key secure and never commit it to version control. Use environment variables for all sensitive configuration.
