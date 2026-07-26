# 🚀 QuickAI — Multi-Purpose AI-Powered SaaS Platform

[![Node.js Version](https://img.shields.io/badge/Node.js-v20%2B-green.svg)](https://nodejs.org/)
[![React Version](https://img.shields.io/badge/React-v18%2F19-blue.svg)](https://react.dev/)
[![Tailwind CSS Version](https://img.shields.io/badge/Tailwind_CSS-v4-38bdf8.svg)](https://tailwindcss.com/)
[![Database](https://img.shields.io/badge/Database-PostgreSQL-blue)](https://www.postgresql.org/)
[![Authentication](https://img.shields.io/badge/Auth-Clerk-6c47ff)](https://clerk.com/)
[![Image Processing](https://img.shields.io/badge/Cloud-Cloudinary-f33f43)](https://cloudinary.com/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

QuickAI is a state-of-the-art, multi-purpose AI-Powered SaaS Platform. It brings together powerful text generation, image manipulation, and document analysis models under a sleek, modern dashboard. Powered by a React frontend and Express backend, it includes optional authentication fallbacks for frictionless development and robust integrations for production.

---

## 🧭 Table of Contents

- [✨ Key Features](#-key-features)
- [🖥️ System Architecture](#️-system-architecture)
- [🛠️ Tech Stack](#️-tech-stack)
- [⚙️ Environment Configuration](#️-environment-configuration)
- [🚀 Quick Start Guide](#-quick-start-guide)
- [📡 API Documentation](#-api-documentation)
- [💡 Smart Developer Fallbacks (Dev Mode)](#-smart-developer-fallbacks-dev-mode)
- [🐛 Troubleshooting & Support](#-troubleshooting--support)
- [🎯 Production Readiness Checklist](#-production-readiness-checklist)

---

## ✨ Key Features

QuickAI offers a comprehensive suite of AI tools designed to cover text, graphics, and career analysis:

*   ✍️ **AI Writer (Article Generator)**: Generate complete, high-quality articles based on custom prompts and desired lengths. Powered by the Gemini API with smart rate-limiting protection.
*   💡 **AI Blog Title Suggester**: Instantly generate 5 catchy, optimized blog title ideas for any topic or target audience.
*   🎨 **AI Text-to-Image Generator**: Create visual assets directly from text prompts. (Runs in high-fidelity stub mode in development, ready for production ClipDrop integration).
*   🧼 **AI Background Remover**: Automatically detect and isolate subjects, removing backgrounds from images using Cloudinary.
*   🖌️ **AI Object Eraser**: Upload images, specify objects, and let AI seamlessly erase them from the workspace.
*   📄 **AI Resume Reviewer**: Upload your CV or Resume in PDF format and receive immediate structured critique and improvement scores.
*   👥 **Community Gallery**: Publish your AI creations to a shared community hub, check out other users' creations, and like or bookmark them.

---

## 🖥️ System Architecture

QuickAI uses a decoupled architecture where the client communicates with the backend API. It handles authentication seamlessly via Clerk and integrates several external APIs:

```mermaid
sequenceDiagram
    autonumber
    actor User as User Browser
    participant Client as React + Vite (Port 5173)
    participant Auth as Clerk Auth Service
    participant Server as Express Server (Port 3000)
    participant DB as PostgreSQL (Neon)
    participant Cloud as Cloudinary / API Services

    User->>Client: Open Application & Authenticate
    Client->>Auth: Validate Credentials
    Auth-->>Client: Return Session JWT Tokens
    
    User->>Client: Request AI Operation (e.g. Upload Resume)
    Client->>Server: POST /api/ai/resume-review (with JWT & PDF)
    Note over Server: Server decodes JWT via Clerk Middleware
    
    alt JWT Valid & API Keys Present
        Server->>Cloud: Upload Temporary File / Process Image
        Cloud-->>Server: Return Hosted URL / Metadata
        Server->>DB: Record User Creation & Usage
        Server-->>Client: Send Successful JSON Response
    else Developer Mode (No Keys/Test Mode)
        Server->>Server: Load Mock Dev Stubs
        Server-->>Client: Send Mock Success JSON
    end
    
    Client-->>User: Display AI Result in UI
```

---

## 🛠️ Tech Stack

### Frontend (Client)
*   **Framework**: [React 19](https://react.dev/) + [Vite 7](https://vite.dev/) (with Hot Module Replacement)
*   **Styling**: [Tailwind CSS 4](https://tailwindcss.com/) for fluid, modern responsive layouts
*   **Routing**: React Router
*   **Notifications**: React Hot Toast
*   **Content Display**: React Markdown for beautiful text readability
*   **HTTP Client**: Axios with pre-configured baseUrl configurations

### Backend (Server)
*   **Runtime**: [Node.js](https://nodejs.org/) (Express 5.1)
*   **Authentication**: [Clerk Express SDK](https://clerk.com/)
*   **Database Integration**: PostgreSQL (Neon Database connection)
*   **File Handlers**: Multer for processing multipart form uploads
*   **Media Processing**: [Cloudinary SDK](https://cloudinary.com/)
*   **AI Integration**: OpenAI SDK wrapped to support Google Gemini models
*   **Task Runners**: Nodemon for hot reloading backend systems

---

## ⚙️ Environment Configuration

To run QuickAI locally or in production, create environment files based on the templates below.

### 📝 Backend Environment Setup (`/server/.env`)
Create a file named `.env` inside the `server` directory:

```env
PORT=3000

# PostgreSQL database URI (e.g. Neon Database)
DATABASE_URL=postgresql://user:password@localhost:5432/quickai

# Clerk Authentication Keys (Optional in Dev Mode, Required in Production)
CLERK_SECRET_KEY=your_clerk_secret_key

# Cloudinary Image Upload Service (For Image uploads & Background Removal)
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

# Gemini / OpenAI Key (For Article Generation, Resume reviews, etc)
GEMINI_API_KEY=your_gemini_api_key
```
> 💡 *Note: The template file is located at [server/.env.example](file:///c:/Users/himan/Downloads/QuickAI-main/QuickAI-main/server/.env.example).*

---

### 📝 Frontend Environment Setup (`/client/.env`)
Create a file named `.env` inside the `client` directory:

```env
# Clerk Publishable Key (Optional in Dev Mode, Required in Production)
VITE_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key

# API Server URL
VITE_API_BASE_URL=http://localhost:3000/api
```
> 💡 *Note: The template file is located at [client/.env.example](file:///c:/Users/himan/Downloads/QuickAI-main/QuickAI-main/client/.env.example).*

---

## 🚀 Quick Start Guide

You can launch both the frontend and backend servers using the scripts below.

### Option A: The One-Click Batch Script (Windows)
Double-click the `start.bat` file in the root directory, or execute it in your terminal:
```bash
.\start.bat
```
This script will automatically install any missing dependencies and start both servers in parallel.

---

### Option B: Step-by-Step Terminal Start (All OS)

#### Step 1: Start the Backend Server
```bash
cd server
npm install
npm run server
```
*Expected Output:*
```text
✅ QuickAI Server running on port 3000
📍 Frontend URL: http://localhost:5173
📍 API URL: http://localhost:3000/api
📍 Mode: Development (Auth Disabled)
```

#### Step 2: Start the Frontend React Client
In a new terminal window:
```bash
cd client
npm install
npm run dev
```
*Expected Output:*
```text
  ➜  Local:   http://localhost:5173/
  ➜  Network: use --host to expose
```

Now, navigate to **[http://localhost:5173](http://localhost:5173)** in your browser!

---

## 📡 API Documentation

All routes (except `/`) are prefixed with `/api` and expect JSON requests or standard FormData for image uploads.

### AI Endpoints (`/api/ai`)

| Method | Endpoint | Description | Expected Request Body / File |
| :--- | :--- | :--- | :--- |
| `POST` | `/generate-article` | Generates a complete article block | `{ "prompt": "AI trends", "length": "medium" }` |
| `POST` | `/generate-blog-title` | Generates 5 high-converting titles | `{ "prompt": "Self-improvement hacks" }` |
| `POST` | `/generate-image` | Generates text-to-image preview urls | `{ "prompt": "A futuristic city in neon", "publish": false }` |
| `POST` | `/remove-image-background` | Removes background from an image | Form-Data: `image` (File) |
| `POST` | `/remove-image-object` | Erases specified object from image | Form-Data: `image` (File), `object` (String) |
| `POST` | `/resume-review` | Analyzes resume PDF for feedback | Form-Data: `resume` (File) |

### User Endpoints (`/api/user`)

| Method | Endpoint | Description | Request Parameters / Headers |
| :--- | :--- | :--- | :--- |
| `GET` | `/get-user-creations` | Fetches creations created by user | JWT Auth Header |
| `GET` | `/get-published-creations` | Fetches creations shared with community | JWT Auth Header |
| `POST` | `/toggle-like-creation` | Toggles like/heart state for creation | `{ "creationId": "creation_db_uuid" }` |

---

## 💡 Smart Developer Fallbacks (Dev Mode)

QuickAI comes with built-in sandbox defaults so developers can test the entire workflow without registering third-party accounts:
1. **Optional Clerk Authentication**: If `CLERK_SECRET_KEY` is not present, the system bypasses JWT validation, assigning a mock user with `1,000` free credits.
2. **AI Rate-Limit Fallbacks**: If you exceed Gemini API free tier limits, the endpoints gracefully supply realistic mock answers (Markdown articles, blog suggestions, etc.) instead of throwing error codes.
3. **Mock Image Generator**: When ClipDrop keys are missing, the generator delivers pre-styled, relevant placeholders to keep the client interface intact.
4. **Local Development Bypass**: Features are unlocked globally while `NODE_ENV` is set to development.

---

## 🐛 Troubleshooting & Support

### 🔌 Port Conflict (3000 or 5173 already occupied)
Check what processes are locking the port and terminate them:
```powershell
# Windows PowerShell
netstat -ano | findstr :3000
taskkill /PID <PID> /F

# Linux/macOS Terminal
lsof -ti:3000 | xargs kill -9
```

### 🗃️ Database Connection Fails
*   Verify your PostgreSQL server status.
*   Ensure that special characters inside your `DATABASE_URL` password are properly URI encoded.
*   If using Neon DB, ensure you have enabled "Pooled Connection" if using serverless cloud functions.

### 🔐 Authentication Loops or Auth Blocks
*   If testing locally, leave Clerk keys empty or set them to `test_clerk_key` to activate sandbox dev-bypass.
*   If deploying to staging, ensure `VITE_CLERK_PUBLISHABLE_KEY` is set on the client and matches the `CLERK_SECRET_KEY` set on the server.

---

## 🎯 Production Readiness Checklist

Before publishing your QuickAI clone live:
- [ ] Set `NODE_ENV=production` on your host provider.
- [ ] Connect a live Neon PostgreSQL database to persist community data.
- [ ] Add real `CLERK_SECRET_KEY` and `VITE_CLERK_PUBLISHABLE_KEY` variables to secure user accounts.
- [ ] Set up real `CLOUDINARY_*` configuration keys for working background and object removals.
- [ ] Get a production-ready Gemini or OpenAI API token to bypass sandbox limits.
- [ ] Update CORS origins in `server.js` to match your deployed domains instead of wildcards.
