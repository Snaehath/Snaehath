# Hi, I'm Snaehath 👋

**AI & Full-Stack Developer.** I train small AI models and build the products around them.

At GoodBards, I built the core of a customer data platform. I have also trained language and speech models from scratch and built desktop tools in Rust.

🟢 **Open to roles** in AI, full-stack, mobile and desktop engineering.

[![Portfolio](https://img.shields.io/badge/Portfolio-2326C9?style=for-the-badge&logo=googlechrome&logoColor=white)](https://snaehath.github.io/portfolio/)
[![Resume](https://img.shields.io/badge/Resume-FFCB45?style=for-the-badge&logo=readdotcv&logoColor=black)](https://snaehath.github.io/portfolio/resume.pdf)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logoColor=white)](https://www.linkedin.com/in/snaehath-p-755997364/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:snaehath972002@gmail.com)

🔊 **[Hear a voice model I trained](https://snaehath.github.io/portfolio/)** at the top of my portfolio.

---

## 🚀 Featured Projects

### 📰 ReadHub

<a href="https://readhub-frontend.vercel.app/"><img src="https://snaehath.github.io/portfolio/projects/readhub.webp" alt="ReadHub home page with a globe of news sources" width="640"></a>

AI news and reading platform with a research agent that answers questions from a news archive and book catalog, with citations.

- **Research agent** that searches in tool rounds and gives numbered citations
- **Multi-provider failover** (Gemini → NVIDIA NIM → OpenRouter) and an SSRF-safe scraper
- **Stale-while-revalidate cache** that hides the delay of a slow news API (10–30 s per call)

`Next.js` `React` `TypeScript` `Node.js` `Express.js` `MongoDB` `SSE`

**[Live demo](https://readhub-frontend.vercel.app/)** · [Frontend](https://github.com/Snaehath/readhub-frontend) · [Backend](https://github.com/Snaehath/readhub-backend) · [Mobile](https://github.com/Snaehath/ReadHub_Mobile)

### 🔎 Spotlight-Win

<a href="https://snaehath.github.io/Win-Spotlight/"><img src="https://snaehath.github.io/portfolio/projects/spotlight-win.webp" alt="Spotlight-Win showing search results" width="640"></a>

Keyboard-first launcher for Windows that finds apps, files and folders as you type.

- **Sub-1 ms search** on a Tantivy index, with typo-tolerant matching
- **10× faster startup** by caching application icons asynchronously
- Built-in calculator, currency conversion and system actions

`Rust` `Tauri` `Tantivy` `Win32 API` `JavaScript`

**[Website](https://snaehath.github.io/Win-Spotlight/)** · [Download](https://github.com/Snaehath/Win-Spotlight/releases/latest) · [Code](https://github.com/Snaehath/Win-Spotlight)

### 🎙️ Byte

<a href="https://snaehath.github.io/Byte/"><img src="https://snaehath.github.io/portfolio/projects/byte.webp" alt="Byte's glowing orb with the status Listening" width="640"></a>

Hands-free voice assistant for Windows. The speech recognition, language model and voice all run locally by default.

- Wake word → **Whisper** → local LLM **tool calling** → spoken reply
- Controls apps, media and system settings, and answers questions about your screen
- Finds your files by voice using Spotlight-Win's index

`Rust` `Tauri` `Whisper` `Ollama`

**[Website](https://snaehath.github.io/Byte/)** · [Code](https://github.com/Snaehath/Byte)

➡️ **[See all my projects](https://snaehath.github.io/portfolio/#products)**

---

## 💼 Experience

### Software Developer, GoodBards
*Full-time, Sep 2025 – May 2026*

- Architected the core of the **customer data platform (CDP)**: unified Contacts and Companies modules and an extensible Custom Field System that lets users expand entity schemas at runtime.
- Developed the **import pipeline** for large-scale CSV uploads, with automated entity provisioning and progress tracking.
- Built the **segmentation engine** for real-time cohort tracking and targeted campaigns.
- Developed the **AI Translation Studio** and a central **Prompt Studio** for versioned agent orchestration.
- Added OCR business-card ingestion, an email marketing engine and a social media hub.

`React` `Next.js` `TypeScript` `Tailwind CSS` `shadcn/ui`

### Deep Learning Engineer, CMRL (Chennai Metro)
*Internship, Mar – May 2024*

- Built a **vehicle classification system** with HSV color detection and OCR, and integrated it into metro POS machines through a Flask API. Each vehicle is processed in under 2 seconds.

`Python` `YOLOv8` `OpenCV` `OCR` `Flask`

---

## 🛠️ Tech Stack

**AI / ML**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=black)
![YOLOv8](https://img.shields.io/badge/YOLOv8-111F68?style=for-the-badge)
![Whisper](https://img.shields.io/badge/Whisper-412991?style=for-the-badge)
![ComfyUI](https://img.shields.io/badge/ComfyUI-2326C9?style=for-the-badge)
![SFT / DPO](https://img.shields.io/badge/SFT%20%2F%20DPO-2326C9?style=for-the-badge)
![RAG](https://img.shields.io/badge/RAG-2326C9?style=for-the-badge)
![Tool-calling agents](https://img.shields.io/badge/Tool--calling%20agents-2326C9?style=for-the-badge)

**Languages**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=for-the-badge)

**Frontend & Mobile**

![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React Native](https://img.shields.io/badge/React%20Native-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=black)

**Backend & APIs**

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![REST APIs](https://img.shields.io/badge/REST%20APIs-2326C9?style=for-the-badge)
![WebSockets](https://img.shields.io/badge/WebSockets-2326C9?style=for-the-badge)
![SSE](https://img.shields.io/badge/SSE-2326C9?style=for-the-badge)
![OAuth](https://img.shields.io/badge/OAuth-2326C9?style=for-the-badge)

**Databases**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-FF4438?style=for-the-badge&logo=redis&logoColor=white)

**Desktop & Tools**

![Tauri](https://img.shields.io/badge/Tauri-24C8DB?style=for-the-badge&logo=tauri&logoColor=black)
![Win32 API](https://img.shields.io/badge/Win32%20API-0078D4?style=for-the-badge)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude%20Code-D97757?style=for-the-badge&logo=claude&logoColor=white)

---

## 🏆 Hackathons

- **Bessemer Tech Catalyst (2026):** built [TBX Finance Assistant](https://github.com/DoxxKnight-Studios/tbx-finance-assistant), a finance chatbot that answers from PostgreSQL through validated, parameterized SQL.
- **Mammathon (2025):** built Pirate Land, a real-time Web3 arcade game with one-click Para onboarding and on-chain move verification via Celestia.

## 🎓 Education

**B.Tech in Artificial Intelligence and Data Science**, 2020–2024
Sri Venkateswara College of Engineering (SVCE)

**Certifications:** React: The Complete Guide (Udemy) · [Scientific Computing with Python](https://www.freecodecamp.org/certification/Snaehath/scientific-computing-with-python-v7) (freeCodeCamp) · Web Dev Bootcamp (Udemy)
