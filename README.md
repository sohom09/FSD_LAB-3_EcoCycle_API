<div align="center">

# 🌿 EcoCycle – E-Waste Collection Portal

**A modern, production-quality web application showcasing all major HTML5 Browser APIs**

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](LICENSE)

> 🎓 **MCA Full Stack Development — LAB 3 | Christ University, Bangalore**  
> A fully interactive e-waste recycling portal demonstrating the power of native HTML5 APIs without any backend dependency.

</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Live Demo](#-live-demo)
- [Features & APIs Covered](#-features--apis-covered)
- [File Structure](#-file-structure)
- [Pages & Demos](#-pages--demos)
- [Getting Started](#-getting-started)
- [Technologies Used](#-technologies-used)
- [Screenshots](#-screenshots)
- [Author](#-author)
- [License](#-license)

---

## 🌍 Overview

**EcoCycle** is a fully client-side, single-folder web application built to demonstrate all major **HTML5 Browser APIs** in a real-world, contextually relevant application — an **E-Waste Collection & Recycling Portal**.

The application simulates a professional recycling company platform where users can:
- Schedule e-waste pickups from their doorstep
- Locate nearby collection centers using GPS
- Earn eco-points and track their environmental impact
- Get real-time pickup status updates

Every page in this project is dedicated to demonstrating a specific HTML5 API with rich UI, animations, and practical interactions.

---

## 🚀 Live Demo

> Open `index.html` directly in any modern browser — **no server or installation required!**

```bash
# Clone the repository
git clone https://github.com/sohom09/FSD_LAB-3_EcoCycle_API.git

# Navigate into the folder
cd FSD_LAB-3_EcoCycle_API

# Open in browser
start index.html   # Windows
open index.html    # macOS
```

---

## ✨ Features & APIs Covered

| # | HTML5 API | File | Description |
|---|-----------|------|-------------|
| 1 | 🗺️ **Geolocation API** | `geolocation.html` | Detects user's GPS location and finds nearest e-waste collection centers on an interactive map |
| 2 | 🖱️ **Drag & Drop API** | `dragdrop.html` | Categorize e-waste items by dragging them into correct recycling bins |
| 3 | 📢 **Web Notifications API** | `notifications.html` | Send browser push notifications for pickup reminders and eco-alerts |
| 4 | 🎨 **Canvas API** | `canvas.html` | Draw dynamic charts, eco-impact visualizations and an interactive sketch pad |
| 5 | 🎵 **Web Audio API** | `audio.html` | In-browser audio player with waveform visualization, EQ controls, and recording |
| 6 | 💾 **Local Storage API** | `localstorage.html` | Persist user preferences, eco-points, and pickup history client-side |
| 7 | 📁 **File API** | `fileapi.html` | Upload, read, and preview e-waste images and documents client-side |
| 8 | 🔌 **WebSocket API** | `websocket.html` | Simulated real-time pickup status and live chat with support agents |
| 9 | 📋 **Clipboard API** | `clipboard.html` | Copy pickup codes, tracking IDs, and eco-tips with one click |
| 10 | 🎬 **HTML5 Video** | `video.html` | Embedded video player with custom controls and eco-awareness content |
| ⭐ | **Main Portal** | `index.html` | Full landing page combining all APIs with rich UI, animations, and interactions |

---

## 📁 File Structure

```
FSD_LAB-3_EcoCycle_API/
│
├── 📄 index.html           # Main EcoCycle landing page (all APIs integrated)
├── 📄 geolocation.html     # Geolocation API demo
├── 📄 dragdrop.html        # Drag & Drop API demo
├── 📄 notifications.html   # Web Notifications API demo
├── 📄 canvas.html          # Canvas API demo
├── 📄 audio.html           # Web Audio API demo
├── 📄 localstorage.html    # Local Storage API demo
├── 📄 fileapi.html         # File API demo
├── 📄 websocket.html       # WebSocket API demo
├── 📄 clipboard.html       # Clipboard API demo
├── 📄 video.html           # HTML5 Video API demo
│
├── 🖼️  img1.jpg            # Hero section image
├── 🖼️  img2.jpg            # About section image
├── 🖼️  img3.webp           # Services section image
│
├── 🎵 audio.mp3            # Sample audio for Web Audio API demo
├── 🎬 video.mp4            # Sample video for HTML5 Video demo
│
└── 📖 README.md            # Project documentation
```

---

## 📄 Pages & Demos

### 🏠 Main Landing Page — `index.html`
The flagship EcoCycle portal featuring:
- Animated hero section with particle effects & glowing orbs
- Sticky navigation with scroll-based shrink effect
- Scroll progress bar
- Keyboard shortcut hints (`Alt+S` to schedule)
- Double-click "like" on benefit cards
- Mouseover tooltips on service cards
- Animated counter stats on scroll (Intersection Observer)
- Multi-step pickup scheduling form
- Responsive mobile navigation drawer

### 🗺️ Geolocation — `geolocation.html`
- One-click GPS location detection
- Nearest collection center finder
- Distance calculations
- Map coordinates display with accuracy radius

### 🖱️ Drag & Drop — `dragdrop.html`
- Interactive e-waste sorting game
- Category bins: Electronics, Batteries, Cables, Appliances
- Real-time score tracking
- Visual drop zone highlighting
- Touch-friendly interactions

### 📢 Notifications — `notifications.html`
- Request browser notification permissions
- Custom notification templates (Pickup Reminder, Eco Alert, Weekly Report)
- Schedule delayed notifications
- Notification history log

### 🎨 Canvas — `canvas.html`
- Impact visualization charts (bar, pie, line)
- Interactive freehand drawing pad
- Color picker, brush size, eraser tools
- Canvas export as PNG

### 🎵 Audio — `audio.html`
- Full-featured HTML5 audio player
- Real-time waveform visualizer using Web Audio API
- Volume, bass, treble controls
- Playback speed control
- Audio recording via MediaStream API

### 💾 Local Storage — `localstorage.html`
- Eco-points wallet (persisted across sessions)
- Pickup history tracker
- User preferences panel
- Storage usage visualizer
- Clear/export stored data

### 📁 File API — `fileapi.html`
- Drag-and-drop file upload zone
- Image preview with metadata
- File type validation
- CSV reader for bulk item upload
- FileReader API progress indicators

### 🔌 WebSocket — `websocket.html`
- Simulated real-time pickup tracking
- Live chat interface with support bot
- Connection status indicators
- Message history with timestamps

### 📋 Clipboard — `clipboard.html`
- One-click copy for tracking codes, addresses, eco-tips
- Rich text copy (HTML format)
- Paste detection and display
- Clipboard history viewer

### 🎬 Video — `video.html`
- Custom HTML5 video player UI
- Play/pause, seek, volume controls
- Fullscreen toggle
- Picture-in-Picture mode
- Playback speed selector
- Eco-awareness video content

---

## 🛠️ Getting Started

### Prerequisites
- Any modern web browser (Chrome 90+, Firefox 88+, Edge 90+, Safari 14+)
- No Node.js, npm, or server required

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/sohom09/FSD_LAB-3_EcoCycle_API.git

# 2. Open in browser
cd FSD_LAB-3_EcoCycle_API
start index.html
```

### ⚠️ Important Notes

> **Geolocation, Notifications & MediaStream APIs** require either:
> - Running from `localhost` (e.g., VS Code Live Server), **or**
> - A secure HTTPS context
>
> For the best experience, use **VS Code Live Server** extension or any local server.

```bash
# Using Python (if installed)
python -m http.server 8080
# Then open: http://localhost:8080
```

---

## 💻 Technologies Used

| Technology | Purpose |
|-----------|---------|
| **HTML5** | Semantic structure & Browser API access |
| **CSS3** | Animations, Glassmorphism, Flexbox/Grid layouts |
| **Vanilla JavaScript** | DOM manipulation, event handling, API integration |
| **Google Fonts (Inter)** | Modern, clean typography |
| **TailwindCSS CDN** | Utility-class helpers (main landing page) |
| **Web APIs** | Geolocation, Canvas, Audio, Notifications, WebSocket, File, Clipboard, LocalStorage, Drag & Drop, Video |

---

## 🎨 Design Highlights

- 🌙 **Dark-mode hero** with animated particle effects
- 🟢 **EcoCycle green** color palette (`#22c55e` → `#2dd4bf`)
- ✨ **Glassmorphism** cards with blur backdrop
- 🎬 **Micro-animations** — fade-in, float, heartbeat, shimmer
- 📱 **Fully responsive** — mobile-first hamburger navigation
- ♿ **Accessible** — keyboard shortcuts, ARIA-friendly markup

---

## 📸 Screenshots

> *Open the respective `.html` files in your browser to see live demos.*

| Page | Description |
|------|-------------|
| `index.html` | 🏠 Main EcoCycle landing portal |
| `canvas.html` | 🎨 Interactive canvas drawing + charts |
| `dragdrop.html` | 🖱️ E-waste sorting drag & drop game |
| `geolocation.html` | 🗺️ GPS-based collection center finder |
| `audio.html` | 🎵 Audio player with waveform |

---

## 👨‍💻 Author

<div align="center">

**Sohom Chakraborty**  
MCA — 1st Trimester | Christ University, Bangalore  

[![GitHub](https://img.shields.io/badge/GitHub-sohom09-181717?style=for-the-badge&logo=github)](https://github.com/sohom09)
[![Email](https://img.shields.io/badge/Email-sohomchakraborty.tigps.2005%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:sohomchakraborty.tigps.2005@gmail.com)

</div>

---

## 📚 Academic Information

| Field | Details |
|-------|---------|
| **University** | Christ University, Bangalore |
| **Program** | Master of Computer Applications (MCA) |
| **Semester** | 1st Trimester |
| **Subject** | Full Stack Development (FSD) |
| **Lab** | LAB 3 — HTML5 Browser APIs |
| **Academic Year** | 2025–2026 |

---

## 📝 License

This project is licensed under the **MIT License** — feel free to use it for learning and academic purposes.

```
MIT License — Copyright (c) 2025 Sohom Chakraborty
```

---

<div align="center">

**⭐ If you found this helpful, please star the repository! ⭐**

Made with 💚 for a greener planet | EcoCycle © 2025

</div>
