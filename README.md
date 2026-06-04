# 🎓 Incipio — Premium Internship Management Platform

> A high-fidelity, full-stack university internship coordination and career pipeline management system with real-time synchronization, role-based access, Cloudinary secure PDF/image uploads, Groq AI bio enhancement, and a rich messaging inbox.

---

## 📋 Table of Contents

1. [Tech Stack](#-tech-stack)
2. [Features](#-features)
3. [Cloudinary Storage Pipeline — How It Works](#-cloudinary-storage-pipeline--how-it-works)
4. [Application Code Flow](#-application-code-flow)
5. [Project Structure](#-project-structure)
6. [API Reference](#-api-reference)
7. [Getting Started](#-getting-started)
8. [Environment Variables](#-environment-variables)

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Frontend Framework** | React 19 + TypeScript |
| **Bundler / Dev Server** | Vite 6 |
| **Styling** | Tailwind CSS v4 (custom HSL palette — Forest Obsidian, Pristine Teal, Warm Linen) |
| **Icons** | Lucide React |
| **Backend Runtime** | Node.js + Express |
| **Database** | MongoDB via Mongoose ODM |
| **Authentication** | JWT (JSON Web Tokens) + bcryptjs password hashing |
| **Cloud Storage** | **Cloudinary** (secure cloud-hosting for resumes and profile picture avatars) |
| **AI Integration** | **Groq API** (`llama-3.3-70b-versatile` model for profile bio enhancement) |
| **File Uploads** | Multer (temporary server-side stream validation, JPEG/PNG/WEBP and PDF filters) |
| **Concurrency** | `concurrently` — runs frontend + backend in one terminal |

---

## ✨ Features

### 🔐 Authentication & Session System
- Register as Student, Company, Faculty, or Admin
- bcrypt password hashing (salt rounds: 10)
- JWT authentication (7-day expiry)
- Secure token handling via `Authorization: Bearer <token>`

---

### 🏢 Role-Based Portal Views

| Role | Capabilities |
|---|---|
| Student | Apply internships, upload resume, AI bio enhancer |
| Company | Post internships, manage applicants |
| Faculty | Verify students & recruiters, moderate listings |
| Admin | Full system control |

---

### 🎓 Faculty Verification Desk
- Recruiter verification system
- Student validation system
- Internship moderation panel
- Prevents unverified listings from being published

---

### 📋 Internship & Application Flow
- Public internship browsing
- One-click apply system
- Cloudinary resume integration
- Automatic application receipt messaging

---

### 💬 Messaging System
- Threaded inbox by internship + user
- Real-time sync polling
- Chat-style UI with notifications

---

### 👤 Profile & AI Integration
- Cloudinary avatar upload (face-centered cropping)
- AI-powered bio rewriting using Groq API
- Fallback offline bio generator

---

## 📄 Cloudinary Storage Pipeline

1. User uploads file (PDF/Image)
2. Multer validates type & size
3. Temporary server storage
4. Upload to Cloudinary
5. Delete local file
6. Store secure URL in MongoDB

---

## 🌐 API Reference

### Auth
- POST `/api/auth/register`
- POST `/api/auth/login`
- GET `/api/auth/me`

### Users
- GET `/api/users`
- PUT `/api/users/:id`
- POST `/api/users/upload-avatar`
- POST `/api/users/enhance-bio`

### Internships
- GET `/api/internships`
- POST `/api/internships`
- PUT `/api/internships/:id`
- DELETE `/api/internships/:id`

---

## 🚀 Getting Started

### Install
```bash
git clone <repo-url>
cd internship-management-platform
npm install