# Site Map & System Architecture — tech.explainexplore.com

**Platform**: eXplain & eXplore Educational Technology Suite  
**Domain**: `tech.explainexplore.com`  
**App Admin**: Sir Neljohn #techieTeacher explainexplore  
**Contact**: `generalmath11@explainexplore.com`  
**Last Updated**: December 12, 2026  

---

## 1. Ecosystem Overview

The `tech.explainexplore.com` portal serves as the primary infrastructure host and unified access point for the **eXplain & eXplore** digital learning suite. Designed specifically for Grade 11 General Mathematics and classroom management, the ecosystem links four specialized modules:

1. **math@11**: Interactive learning lab, lesson practice, check-ups, and student progress tracking.
2. **ncpclasshub**: Student portal, classroom hub, downloadable learning resources, and achievement badges.
3. **classrecord**: Teacher management suite for gradebooks, attendance, rosters, and DepEd record exports.
4. **testchecker**: Automated assessment grading, optical answer verification, item analysis, and diagnostics.

---

## 2. Directory & Sitemap Hierarchy

### Root Platform
* `/` — Ecosystem Landing Page & Main Hub Dashboard
* `/about` — Platform Architecture, Mission & Contributor Credits
* `/privacy` — Data Privacy Notice (RA 10173 & DepEd Compliance)
* `/terms` — Terms and Conditions of Use
* `/help` — Student & Teacher Quick Start Documentation

### Module 1: math@11
* `/practice` — Interactive Practice Exercises & Step-by-step Lesson Packets
* `/checkup` — Formative & Summative Check-ups (Once-per-lesson limit)
* `/notes` — DepEd Budget of Work Summaries & Formula Reference Guides
* `/leaderboard` — Anonymous Gamified XP & Level Leaderboard

### Module 2: ncpclasshub
* `/portal` — Student Dashboard & Class Announcement Feed
* `/roster` — Public Class Roster Directory (Student Code Lookup)
* `/rewards` — Digital Badges, Achievement Stickers & Mastery Stars
* `/resources` — Curriculum Roadmaps, Video Tutorials & Downloadable Aids

### Module 3: classrecord
* `/teacher-portal` — Teacher Access Panel (One-way Hashed Teacher Codes)
* `/roster-management` — Roster Upload, Student Code Generator & Section Setup
* `/attendance` — Daily Attendance Logger & Participation Tracker
* `/gradebook` — DepEd Class Record Exporter (Scores, XP, Weighted Ratings)

### Module 4: testchecker
* `/checker` — Answer Sheet Scanner & Optical Verification Tool
* `/keys` — Key Generator, Rubric Setup & Scoring Rules
* `/analytics` — Diagnostic Reports, Item Analysis & Score Distribution
* `/sync` — Cloud Storage & Spreadsheet Synchronization Gateway

---

## 3. Data Integration & Infrastructure Endpoints

* **Hosting & CDN**: Edge Distribution & SSL Encryption via GitHub Pages & Cloudflare Pages (`tech.explainexplore.com`)
* **Results Endpoint**: Asynchronous Check-up & Score Submissions via Web Script to Private Teacher Google Drive Folder
* **Roster Data**: Public Section Directory (`roster.json`)
* **Media & Video**: Privacy-Enhanced Embedded Educational Video Tutorials
* **Support & DPO Email**: `generalmath11@explainexplore.com`
