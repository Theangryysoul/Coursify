# 🎓 Coursify

> **Transform YouTube playlists into a distraction-free, structured learning experience.**

[![Live App](https://img.shields.io/badge/Live%20App-getcoursify.vercel.app-blue?style=for-the-badge&logo=vercel)](https://getcoursify.vercel.app)
[![Coursify V2](https://img.shields.io/badge/Coursify%20V2-coursify--v2.vercel.app-7c3aed?style=for-the-badge&logo=vercel)](https://coursify-v2.vercel.app)

---

> 🚀 **New Version Available!**  
> Check out the upgraded **Coursify V2** at [coursify-v2.vercel.app](https://coursify-v2.vercel.app) for enhanced features, optimized UI, and improved performance!

---

## 🔗 Quick Links

- 🌐 **Live Web App:** [https://getcoursify.vercel.app](https://getcoursify.vercel.app)
- 🔥 **Coursify V2:** [https://coursify-v2.vercel.app](https://coursify-v2.vercel.app)
- 🧩 **Coursify Chrome Extension:** [Download Coursify Extension](https://github.com/Theangryysoul/Coursify-extension/releases/download/v1.1.0/Coursify-extension.zip)

---

## 📌 About Coursify

Millions of people learn on YouTube every day, but YouTube is designed for maximum engagement and endless distractions. **Coursify** turns YouTube into a dedicated Personal Learning Platform (PLP):

- 🎯 **Distraction-Free Learning:** Focus purely on course content without comments, recommended sidebar traps, or endless algorithmic feeds.
- 📚 **Structured Library & Folders:** Import single YouTube videos or full playlists and organize them into custom course folders.
- 📊 **Progress & Study Heatmap:** Track completed videos, study session duration, daily consistency, and view visual activity heatmaps.
- ⏯️ **Resume Anywhere:** Seamlessly save watch progress and pick up exactly where you left off.

---

## ✨ Features

- 🎯 **YouTube Playlist & Video Import:** Import any YouTube educational playlist or video with a single click or link.
- 📂 **Course Management & Folders:** Categorize courses by topic, tech stack, or subject.
- 📈 **Learning Analytics & Heatmap:** Visualize daily learning streaks, total time spent studying, and completed milestones.
- 🔐 **Authentication:** Secure account management supporting email/password and Google OAuth authentication.
- 📱 **Responsive Design:** Optimized experience across desktop and mobile devices.
- 🧩 **Browser Extension Integration:** Quick-save YouTube playlists directly into your Coursify library.

---

## 🛠️ Tech Stack

### **Frontend (`/client`)**
- **Framework:** React 19 + TypeScript + Vite
- **Styling:** Tailwind CSS + Radix UI
- **State & Data Fetching:** Zustand + TanStack React Query + Axios
- **Form Handling:** React Hook Form + Zod

### **Backend (`/server`)**
- **Runtime:** Node.js + Express + TypeScript
- **Database:** MongoDB + Mongoose
- **Authentication:** JWT & Google Auth
- **Deployment:** Vercel

---

## 🚀 Getting Started

### Prerequisites
- Node.js (v22 or later recommended)
- `pnpm` (`npm install -g pnpm`)
- MongoDB instance (local or MongoDB Atlas)

### Setup & Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/coursify.git
   cd coursify
   ```

2. **Install dependencies:**
   ```bash
   pnpm install
   ```

3. **Configure Environment Variables:**
   - Create `.env` files in both `server/` and `client/` directories based on sample configurations.

4. **Run Development Server:**
   ```bash
   pnpm dev
   ```
   - Client runs on `http://localhost:5173`
   - Server runs on `http://localhost:5000`

---

## 👨‍💻 Developer

**Developer:** Vishal Verma

## 📜 License

© 2026 Vishal Verma. All rights reserved.
