
<div align="center">

# 🚀 Weblix

### AI-Powered Full-Stack Website Generator

**Turn Your Ideas Into Fully Functional Websites With AI**

Generate, customize, preview, edit, and download websites using the power of Artificial Intelligence.

<br/>

<a href="https://weblix-seven.vercel.app">
<img src="https://img.shields.io/badge/Live%20Demo-Visit%20Weblix-blue?style=for-the-badge&logo=vercel" />
</a>
<a href="https://github.com/SirajAbid17/Weblix">
<img src="https://img.shields.io/badge/GitHub-Repository-black?style=for-the-badge&logo=github" />
</a>

<img src="https://img.shields.io/badge/React-19-blue?style=flat-square&logo=react" />
<img src="https://img.shields.io/badge/Node.js-Backend-green?style=flat-square&logo=node.js" />
<img src="https://img.shields.io/badge/MongoDB-Database-green?style=flat-square&logo=mongodb" />
<img src="https://img.shields.io/badge/AI-Powered-purple?style=flat-square" />

</div>

---

## 📖 About Weblix

**Weblix** is an AI-powered full-stack website generation platform that transforms natural language prompts into modern, responsive websites.

Instead of manually writing hundreds of lines of code, users can simply describe their website requirements and let AI generate the website.

Weblix provides an interactive development experience where users can generate websites, preview results in real time, modify generated code, and download their projects.

The platform combines modern frontend technologies, scalable backend architecture, multiple AI providers, and integrated productivity tools to simplify website development.

## ✨ Key Features

### 🤖 AI Website Generation
- Generate complete websites using text prompts.
- Convert natural language instructions into website code.
- AI-powered website customization.
- Support for multiple AI model providers.
- Generate and improve website designs using AI.

### 👁️ Live Website Preview
- Real-time website preview.
- View generated websites instantly.
- Interactive preview experience.
- Preview generated designs before downloading.

### 💻 Code Editor
- Integrated Monaco Code Editor.
- Edit generated website source code.
- Syntax highlighting.
- Customize generated code.
- Manage website code directly within the platform.

### ✏️ AI Prompt Editing
- Modify generated websites using additional prompts.
- Improve existing website designs.
- Add new sections and components.
- Update website content and styling through AI instructions.

### 📦 Download Website Source Code
- Download generated website projects.
- Export source files using JSZip.
- Get generated project files in a ZIP archive.

### 🔐 Authentication
- User Registration and Login.
- Firebase Authentication.
- JWT-based authentication.
- Protected application features.

### 💳 Subscription & Credit System
- Credit-based usage management.
- Stripe payment integration.
- Subscription management.
- Track available credits.
- Control AI feature usage.

### 📱 Responsive User Interface
- Modern UI design.
- Responsive layouts.
- Smooth animations.
- User-friendly dashboard.

### 🧰 Additional AI Productivity Tools
- AI Resume Analysis.
- Resume Optimization.
- Job Search Assistance.
- Learning Roadmap Generation.
- AI-powered productivity features.

---

## 🛠️ Tech Stack

### Frontend Development

<p>
<img src="https://skillicons.dev/icons?i=react,vite,redux,tailwind,js" />
</p>

- React 19
- Vite
- Tailwind CSS 4
- Redux Toolkit
- React Router
- Motion
- Monaco Editor
- Axios

### Backend Development

<p>
<img src="https://skillicons.dev/icons?i=nodejs,express,js" />
</p>

- Node.js
- Express.js 5
- REST APIs
- JWT Authentication
- bcryptjs
- Cheerio

### Database & Authentication

<p>
<img src="https://skillicons.dev/icons?i=mongodb,firebase" />
</p>

- MongoDB
- Mongoose
- Firebase Authentication
- JWT

### Artificial Intelligence

<p>
<img src="https://skillicons.dev/icons?i=googleai,openai" />
</p>

- Google Gemini
- OpenAI
- Groq
- Mistral AI
- AI Prompt Engineering
- AI Content Generation
- AI Resume Analysis

### Payment Integration

- Stripe
- Subscription Management
- Credit-Based Billing

### Development Tools

<p>
<img src="https://skillicons.dev/icons?i=git,github,vscode,postman,npm" />
</p>

- Git & GitHub
- VS Code
- Postman
- npm
- Prettier
- Recharts
- JSZip

---

## 🏗️ Application Architecture

Weblix follows a full-stack client-server architecture.

```text
                  WEBLIX PLATFORM
                         |
             +-----------+-----------+
             |                       |
          FRONTEND                BACKEND
             |                       |
          React 19               Node.js
             |                       |
            Vite                 Express 5
             |                       |
       Redux Toolkit             REST APIs
             |                       |
       React Router          +-------+-------+
             |               |       |       |
             |             MongoDB  AI APIs Stripe
             |               |       |       |
             +---------------+-------+-------+
                             |
                      AI PROVIDERS
                             |
                  +----------+----------+
                  |          |          |
                Gemini     OpenAI      Groq
                             |
                          Mistral
```

---

## 📂 Project Structure

```text
Weblix/
│
├── Backend/
│   ├── config/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   ├── services/
│   ├── utils/
│   ├── server.js
│   ├── package.json
│   └── .env
│
├── Frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── redux/
│   │   ├── hooks/
│   │   ├── services/
│   │   ├── utils/
│   │   ├── App.jsx
│   │   └── main.jsx
│   │
│   ├── package.json
│   └── vite.config.js
│
└── README.md
```

---

## ⚙️ Installation & Setup

### Prerequisites

Make sure you have installed:

- Node.js
- npm
- MongoDB
- Git

### 1. Clone Repository

```bash
git clone https://github.com/SirajAbid17/Weblix.git
```

### 2. Navigate to Project

```bash
cd Weblix
```

### 3. Setup Backend

```bash
cd Backend
npm install
```

### 4. Configure Environment Variables

Create a `.env` file inside the Backend directory.

```env
PORT=5000
NODE_ENV=development

MONGO_URI=your_mongodb_connection_string

JWT_SECRET=your_jwt_secret

GEMINI_API_KEY=your_gemini_api_key
OPENAI_API_KEY=your_openai_api_key
GROQ_API_KEY=your_groq_api_key
MISTRAL_API_KEY=your_mistral_api_key

STRIPE_SECRET_KEY=your_stripe_secret_key

FRONTEND_URL=http://localhost:5173
```

Configure Firebase and any other credentials required by your backend implementation.

### 5. Start Backend

```bash
npm run dev
```

### 6. Setup Frontend

Open another terminal:

```bash
cd Frontend
npm install
```

### 7. Start Frontend

```bash
npm run dev
```

### 8. Open Application

```text
http://localhost:5173
```

---

## 🔄 How Weblix Works

1. **User Authentication:** Users sign up or log in to access the platform.
2. **Enter Prompt:** Users describe the website they want to create.
3. **AI Processing:** The selected AI provider processes the prompt.
4. **Website Generation:** AI generates the website source code.
5. **Live Preview:** Users preview the generated website.
6. **Code Customization:** Users edit code using Monaco Editor.
7. **AI Editing:** Users can provide additional prompts to improve their website.
8. **Download:** Users download the generated source code as a ZIP file.

---

## 💳 Payment & Credit System

Weblix integrates Stripe to support subscription-based access and credit management.

Key capabilities:

- Credit-Based Usage.
- Stripe Payment Processing.
- Subscription Management.
- AI Feature Usage Management.
- User Credit Tracking.

---

## 🌐 Live Demo

Experience Weblix:

**https://weblix-seven.vercel.app**

---

## 🚀 Deployment

### Frontend
- Deployment Platform: Vercel
- Build Tool: Vite
- Build Command:

```bash
npm run build
```

### Backend
- Runtime: Node.js
- Framework: Express.js
- Database: MongoDB

Configure all production environment variables and API credentials before deployment.

---

## 🎯 Project Goals

Weblix aims to simplify website development through Artificial Intelligence.

The platform focuses on:

- Reducing manual website development time.
- Making website generation accessible through natural language.
- Providing an interactive code editing experience.
- Supporting multiple AI providers.
- Combining AI generation with real-time preview.
- Offering downloadable website source code.

---

## 👨‍💻 Developer

<div align="center">

### Siraj Abid

**Full-Stack Developer | MERN & MEAN Stack | Generative AI & Agentic AI Engineer**

Passionate about building modern web applications, intelligent AI-powered platforms, and scalable software solutions.

<a href="https://github.com/SirajAbid17">
<img src="https://img.shields.io/badge/GitHub-SirajAbid17-black?style=for-the-badge&logo=github" />
</a>

<a href="https://m-siraj-abid-hs17.vercel.app">
<img src="https://img.shields.io/badge/Portfolio-Visit-blue?style=for-the-badge&logo=vercel" />
</a>

<a href="https://www.linkedin.com/in/siraj-abid-0b9124340/">
<img src="https://img.shields.io/badge/LinkedIn-Connect-blue?style=for-the-badge&logo=linkedin" />
</a>

</div>

---

<div align="center">

### 💡 Build Faster. Create Smarter. Powered by AI.

⭐ If you like Weblix, don't forget to star the repository!

**Made with ❤️ by Siraj Abid**

</div>
