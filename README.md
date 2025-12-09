# 🚀 Startup Co-Founder Simulator
**Powered by CrewAI + OpenAI**

🌐 **[View Live Application](https://crewai-startup-co-founder-simulator.vercel.app)**

> **Your AI co-founders, on demand. Describe your startup idea once. A crew of AI co-founders validates the market, architects the tech, and crafts your go-to-market plan—in minutes, not weeks.** ⚡

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![Next.js](https://img.shields.io/badge/Next.js-16-black.svg)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.2-61DAFB.svg)](https://react.dev/)
[![CrewAI](https://img.shields.io/badge/CrewAI-Multi_Agent-purple.svg)](https://www.crewai.com/)
[![Railway](https://img.shields.io/badge/Deploy-Railway-blueviolet.svg)](https://railway.app/)

---

## ✨ What It Does

Startup Co-Founder Simulator is an intelligent startup validation platform that uses a **multi-agent CrewAI workflow** to:

1. **Analyze Your Idea** — Visionary Co-Founder articulates the big picture vision and mission
2. **Validate the Market** — Market Analyst performs deep market research with TAM/SAM/SOM analysis
3. **Design the Tech** — Tech Architect recommends scalable architecture and implementation roadmap
4. **Craft GTM Strategy** — Growth Hacker designs comprehensive go-to-market with acquisition channels

All orchestrated by a Coordinator agent that synthesizes everything into polished, actionable outputs—in a single, beautiful interface with no page reloads.

---

## 🎯 Core Features

### 🤖 **AI-Powered Multi-Agent System**
- **Real OpenAI Integration** — GPT-4.1-mini for intelligent, context-aware analysis
- **5 Specialized Agents** — Visionary, Market Analyst, Tech Architect, Growth Hacker, Coordinator
- **Enhanced Prompts** — Professionally crafted prompts for detailed, actionable outputs
- **Round-Based Analysis** — Idea → Validation → Tech → GTM progression

### 📊 **Rich Visualizations**
- **Live Transcript** — Real-time crew discussion with agent avatars and activity indicators
- **Artefact Tabs** — Pitch Summary, Market Analysis, Tech Stack, GTM Plan
- **Decision Timeline** — Track key decisions and milestones across rounds
- **Progress Tracking** — Visual progress bars and status indicators

### 🎨 **Modern UI/UX**
- **Single-Page Architecture** — Smooth state-driven transitions, no page reloads
- **Dark/Light Mode** — Beautiful theme with system preference support
- **Mobile-First Design** — Fully responsive with 44px+ touch targets, optimized layouts
- **Animated Transitions** — Smooth section transitions and micro-interactions
- **Hero Video Background** — Engaging video backgrounds with theme-aware switching

### 📱 **Full Feature Set**
| Feature | Description |
|---------|-------------|
| 🎯 **Idea Round** | Vision and mission articulation with market opportunity |
| 📈 **Validation Round** | Comprehensive market analysis with TAM/SAM/SOM |
| 🏗️ **Tech Round** | Technical architecture and implementation roadmap |
| 🚀 **GTM Round** | Go-to-market strategy with channels and tactics |
| 👥 **Agent Avatars** | Visual representation of active agents with typing indicators |
| 📤 **Export Options** | Download as Markdown, JSON, or copy to clipboard |
| 🎤 **Voice Input** | Speech-to-text for idea input (browser API) |
| 🔗 **Share Projects** | Generate shareable links for your startup analyses |
| 📊 **Dashboard** | View and manage past startup simulations |
| 🔄 **Compare Ideas** | Side-by-side comparison of multiple startup concepts |
| 📄 **Pitch Deck Generator** | AI-powered HTML pitch deck generation |
| ⚙️ **Agent Configuration** | Customize agent personalities and focus areas |
| 📈 **Round Progress** | Visual progress tracker with auto-continue option |
| 🔍 **Live Project View** | Read-only shared project view with live updates |
| 💾 **Database Status** | Real-time Supabase connectivity indicator |

---

## 🏗️ Tech Stack

### **Frontend** ⚛️
| Technology | Purpose |
|------------|---------|
| **Next.js 16** | React 19.2 with App Router |
| **TypeScript** | Type-safe development |
| **Tailwind CSS** | Utility-first styling with design tokens |
| **Radix UI** | Accessible, unstyled component primitives |
| **next-themes** | Dark/light mode with system preference |
| **Lucide Icons** | Modern icon set |

### **Backend** 🐍
| Technology | Purpose |
|------------|---------|
| **FastAPI** | High-performance Python API |
| **CrewAI** | Multi-agent AI orchestration |
| **OpenAI GPT-4.1-mini** | Intelligent analysis and generation |
| **Pydantic v2** | Data validation and serialization |
| **langchain-openai** | OpenAI integration layer |

### **Data & Cache** 💾
| Technology | Purpose |
|------------|---------|
| **Supabase** | PostgreSQL persistence (schema: `cofounder`) |
| **Upstash Redis** | Job queue & caching (prefix: `cofounder`) |

### **External APIs** 🔌
| API | Purpose |
|-----|---------|
| **OpenAI** | GPT-4.1-mini for multi-agent analysis |

### **Deployment** 🚀
| Platform | Service |
|----------|---------|
| **Vercel** | Frontend hosting |
| **Railway** | Backend API |

---

## 📖 User Guide

### Getting Started

1. **Enter Your Idea** — Describe your startup idea, industry, and target audience
2. **Choose Round** — Start with "Idea" or jump to specific rounds (Validation, Tech, GTM)
3. **Watch the Crew** — See agents discuss and refine your idea in real-time
4. **Explore Artefacts** — Review Pitch Summary, Market Analysis, Tech Stack, GTM Plan
5. **Export Results** — Download as Markdown/JSON or copy to clipboard

### Understanding Your Results

| Section | What It Shows |
|---------|---------------|
| **Pitch Summary** | Vision statement, mission, and long-term impact |
| **Market Analysis** | TAM/SAM/SOM sizing, competitive landscape, trends |
| **Tech Stack** | Architecture design, technology recommendations, roadmap |
| **GTM Plan** | Customer acquisition channels, launch strategy, pricing |
| **Timeline** | Key decisions and milestones across rounds |

### Pro Tips

- **Be specific** with your idea description for better analysis
- **Include industry and audience** for more accurate market validation
- **Use multiple rounds** to get comprehensive analysis
- **Compare ideas** to evaluate different concepts side-by-side
- **Export results** to share with co-founders or investors
- **Configure agents** to customize personality and focus areas

---

## 🎨 Customization

### Theme Options
- ☀️ **Light Mode** — Clean, professional interface
- 🌙 **Dark Mode** — Easy on the eyes
- 🖥️ **System** — Follows OS preference

### Agent Configuration
- **Personality Settings** — Bold, Conservative, or Balanced for each agent
- **Focus Areas** — Custom focus areas (e.g., "AI/ML", "serverless", "mobile-first")
- **Enable/Disable Agents** — Control which agents participate

### Analysis Options
- **Round Selection** — Choose specific rounds or run full analysis
- **Auto-Continue** — Automatically proceed to next round when complete
- **Multi-Round** — Track progress across Idea → Validation → Tech → GTM

---

## 📊 Performance

| Metric | Value |
|--------|-------|
| Analysis Time | ~30-60 seconds per round |
| Frontend Bundle | Optimized with code splitting |
| Lighthouse Score | 90+ |
| Mobile Ready | ✅ Yes (fully responsive) |
| Touch Targets | ✅ 44px+ minimum |

---

## 🛡️ Security

- ✅ API key validation and error handling
- ✅ CORS protection for API endpoints
- ✅ Environment variables for all secrets
- ✅ Input sanitization and validation
- ✅ Supabase RPC functions (schema not exposed)
- ✅ Rate limiting via Redis (optional)

---


## 👨‍💻 Creator

**Derril Filemon**

This project demonstrates proficiency in:
- 🤖 **AI/ML Integration** — CrewAI multi-agent workflows, OpenAI GPT-4.1-mini, enhanced prompts
- ⚛️ **Modern React** — Next.js 16, React 19.2, Server Components, App Router
- 🐍 **Python Backend** — FastAPI, async/await, Pydantic, error handling
- 🎨 **UI/UX Design** — Responsive design, animations, accessibility, mobile-first
- ☁️ **Cloud Architecture** — Supabase, Redis, Railway, Vercel
- 🔧 **DevOps** — CI/CD, environment management, health checks, monitoring
- 📊 **Database Design** — PostgreSQL schema design, RPC functions, migrations
- 🎯 **Product Thinking** — User journey optimization, feature prioritization

---

## 🙏 Acknowledgments

- **[CrewAI](https://www.crewai.com/)** — Multi-agent orchestration framework
- **[OpenAI](https://openai.com/)** — GPT-4.1-mini API
- **[Supabase](https://supabase.com/)** — Database & auth
- **[Upstash](https://upstash.com/)** — Redis caching
- **[Railway](https://railway.app/)** — Backend deployment
- **[Vercel](https://vercel.com/)** — Frontend hosting
- **[Radix UI](https://www.radix-ui.com/)** — Accessible component primitives
- **[Tailwind CSS](https://tailwindcss.com/)** — Utility-first CSS framework

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

<div align="center">

[Live Demo](https://crewai-startup-co-founder-simulator.vercel.app) 

Made with ❤️ and ☕ by [Derril Filemon](https://github.com/derril-tech)

</div>
