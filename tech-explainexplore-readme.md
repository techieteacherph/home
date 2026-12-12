# tech.explainexplore.com — Ecosystem Repository & Developer Guide

**Platform**: eXplain & eXplore Educational Technology Suite  
**Domain**: `tech.explainexplore.com`  
**App Admin**: Sir Neljohn #techieTeacher explainexplore  
**Contact Email**: `generalmath11@explainexplore.com`  
**Last Updated**: December 12, 2026  

---

## 1. Project Overview

`tech.explainexplore.com` is an all-in-one web repository and infrastructure host for the **eXplain & eXplore** educational suite, focused on Grade 11 General Mathematics instruction and classroom management. The platform unites four web applications into a single ecosystem:

1. **`math@11`**: Interactive learning lab with practice modules, check-ups, DepEd Budget of Work notes, and gamified XP leaderboards.
2. **`ncpclasshub`**: Student portal, learning resource download center, curriculum roadmaps, and digital achievement badges.
3. **`classrecord`**: Teacher management hub for section rosters, attendance tracking, and DepEd class record score exports.
4. **`testchecker`**: Optical answer sheet grading tool, answer key configurator, and diagnostic item analysis engine.

---

## 2. Repository Directory Structure

```
tech.explainexplore.com/
│
├── index.html                   -> Homepage & Ecosystem Hub
├── privacy.html                 -> Data Privacy Notice (RA 10173 Compliant)
├── terms.html                   -> Terms & Conditions of Use
├── sitemap.md                   -> System Architecture & URL Structure
│
├── math11/                      -> Grade 11 General Math App
│   ├── index.html               -> App Shell & Lesson Directory
│   ├── practice.html            -> Interactive Problem Engine
│   ├── checkup.html             -> Formative & Summative Check-up Engine
│   └── leaderboard.html         -> Gamified Leaderboard View
│
├── ncpclasshub/                 -> Student & Classroom Portal
│   ├── index.html               -> Student Portal Dashboard
│   ├── rewards.html             -> Achievement Badges & Sticker Gallery
│   └── resources/               -> Downloadable Study Aids & Roadmaps
│
├── classrecord/                 -> Teacher Management Suite
│   ├── index.html               -> Teacher Panel (Hashed Access Code Auth)
│   ├── roster.html              -> Student Roster & Code Manager
│   └── export.html              -> DepEd Score & Gradebook Exporter
│
├── testchecker/                 -> Grading & Assessment Engine
│   ├── index.html               -> Answer Sheet Scanner & Verification Tool
│   └── analytics.html           -> Item Analysis & Score Distribution
│
└── assets/                      -> Static Assets & Media CDN
    ├── css/                     -> Brand Styles (Navy Blue #0A192F & Electric Cyan #00E5FF)
    ├── js/                      -> Shared Engine & LocalStorage Script Modules
    └── img/                     -> Mascot Graphics (Star & Crescent Moon)
```

---

## 3. Technology Stack & Deployment

* **Frontend Engine**: HTML5, Modern Vanilla JavaScript (ES6+), CSS Grid/Flexbox with PWA Offline LocalStorage support.
* **Hosting & CDN**: GitHub Pages + Cloudflare Pages static site hosting (`tech.explainexplore.com`).
* **Backend Storage**: Asynchronous Web Scripts connected to private teacher Google Drive folders and Google Sheets endpoints.
* **Security & Auth**: Client-side one-way cryptographic hashing for teacher access codes, strict Student Code isolation, HTTPS SSL protection.

---

## 4. Configuration & Deployment Steps

1. **Clone Repository**:
   ```bash
   git clone git@github.com:explainexplore/tech.explainexplore.com.git
   cd tech.explainexplore.com
   ```

2. **Configure App Endpoints**:
   Update `assets/js/config.js` with your deployment endpoints:
   ```javascript
   const CONFIG = {
     DOMAIN: "tech.explainexplore.com",
     CONTACT_EMAIL: "generalmath11@explainexplore.com",
     RESULTS_ENDPOINT: "YOUR_GOOGLE_APPS_SCRIPT_WEB_APP_URL",
     ROSTER_PATH: "./data/roster.json"
   };
   ```

3. **Deploy to Hosting**:
   Push updates to the `main` branch to trigger automated static site deployment on GitHub Pages or Cloudflare Pages.

---

## 5. Contact & Support

For technical inquiries, bug reports, or access setup, reach out to:
* **Lead Developer / App Admin**: Sir Neljohn #techieTeacher explainexplore
* **Support Email**: `generalmath11@explainexplore.com`
* **Official Website**: `tech.explainexplore.com`
