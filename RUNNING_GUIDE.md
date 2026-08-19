# Comprehensive Setup & Running Guide: Internship Management System

This document provides complete, step-by-step instructions to set up, install, configure, and run the **MindMerge TalentBridge - Internship Management System** from scratch.

---

## 🏗️ Tech Stack Overview

The project is built on the **MERN** stack:
*   **Frontend**: React (with Vite, Tailwind CSS, Lucide React, Framer Motion, Axios)
*   **Backend**: Node.js & Express.js (with Mongoose, JWT, bcryptjs, Multer for file uploads, Razorpay for payments)
*   **Database**: MongoDB

---

## 📋 Prerequisites

Before setting up the project, make sure you have the following installed on your machine:

1.  **Node.js** (v18.x or higher, recommended v20+ or v24+):
    *   [Download Node.js](https://nodejs.org/)
    *   Verify installation in your terminal:
        ```bash
        node -v
        npm -v
        ```
2.  **MongoDB Server** (v6.x or higher):
    *   [Download MongoDB Community Server](https://www.mongodb.com/try/download/community)
    *   Ensure MongoDB is installed. On Windows, it is typically installed in `C:\Program Files\MongoDB\Server\<version>\bin\mongod.exe`.
3.  **Git** (Optional, to clone/manage version control).

---

## 📂 Project Directory Structure

```text
📁 internship-management-system/    <-- Project Root
├── 📁 client/                       <-- React Frontend
│   ├── 📁 src/
│   │   ├── 📁 api/
│   │   ├── 📁 components/
│   │   ├── 📁 context/
│   │   ├── 📁 layouts/
│   │   ├── 📁 pages/
│   │   ├── 📁 routes/
│   │   └── styles.css
│   ├── .env.example
│   └── package.json
├── 📁 server/                       <-- Express Backend API
│   ├── 📁 src/
│   │   ├── 📁 config/               <-- Database config & seeds
│   │   ├── 📁 controllers/
│   │   ├── 📁 middleware/
│   │   ├── 📁 models/               <-- Mongoose Schemas (User, Project, etc.)
│   │   ├── 📁 routes/
│   │   ├── 📁 utils/
│   │   └── app.js & server.js
│   ├── .env.example
│   └── package.json
├── 📁 scripts/                      <-- Utility & Run scripts
│   └── dev.js                       <-- Orchestration dev runner
├── package.json                     <-- Root package config
└── README.md
```

---

## ⚙️ Step-by-Step Installation

### Step 1: Clone or Open the Repository
Open your terminal (PowerShell, Command Prompt, or Bash) and navigate to the project root folder.

---

### Step 2: Install Dependencies

You can install all dependencies for both **client** and **server** at once using the root helper script, or do it manually for each directory.

#### Option A: Install All at Once (Recommended)
From the root directory of the project, run:
```bash
npm run install:all
```
This runs `npm install` inside both the `server/` and `client/` directories automatically.

#### Option B: Install Manually
If you prefer to install them folder by folder:

1.  **Backend Dependencies (`server` directory)**:
    ```bash
    cd server
    npm install
    ```
2.  **Frontend Dependencies (`client` directory)**:
    ```bash
    cd ../client
    npm install
    ```

---

### Step 3: Configure Environment Variables (`.env` Files)

Both frontend and backend require a `.env` file to store configuration settings.

#### 🔑 1. Backend Environment Configuration (`server/.env`)
Navigate to the `server/` directory, copy the template `.env.example`, and rename it to `.env`:
*   **On Windows (PowerShell)**:
    ```powershell
    copy .env.example .env
    ```
*   **On macOS/Linux/Git Bash**:
    ```bash
    cp .env.example .env
    ```

Open `server/.env` in a text editor and fill in/verify the parameters:
```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/mindmerge_talentbridge
JWT_SECRET=dev_mindmerge_talentbridge_change_me_7f3f8027bff04d1ca12e
JWT_EXPIRES_IN=7d
CLIENT_URL=http://localhost:5173

# Razorpay credentials (if payment gateway features are active)
RAZORPAY_KEY_ID=rzp_test_Szoohayu9BaAtV
RAZORPAY_KEY_SECRET=q4fadJQkhkSUxhpx2cIz6rhA
RAZORPAY_WEBHOOK_SECRET=ninico_secret_w1e2b3h4o5o6k7
```

#### 🔑 2. Frontend Environment Configuration (`client/.env`)
Navigate to the `client/` directory, copy the template `.env.example`, and rename it to `.env`:
*   **On Windows (PowerShell)**:
    ```powershell
    copy .env.example .env
    ```
*   **On macOS/Linux/Git Bash**:
    ```bash
    cp .env.example .env
    ```

Open `client/.env` in a text editor and verify:
```env
VITE_API_URL=/api
VITE_API_PROXY_TARGET=http://localhost:5000
```

---

## 🚀 Running the Project

The project is equipped with a smart orchestration script (`scripts/dev.js`) that automates starting MongoDB, the Express backend, and the React frontend in a single command.

### Option A: Run Everything via the Root Command (Recommended)
Make sure your terminal is in the project root directory, then run:
```bash
npm run dev
```

**What this script does behind the scenes:**
1.  **MongoDB**: Checks if MongoDB is already running on port `27017`. If not, it attempts to locate `mongod.exe` / `mongod` on your system and starts it, saving database files locally under the `data/` folder in the project root.
2.  **Backend API**: Checks if port `5000` is open. If not, it runs `npm run dev` in the `server` folder (starts the server with `nodemon` for auto-reloading).
3.  **Frontend App**: Runs `npm run dev` in the `client` folder (starts the Vite server, usually on `http://localhost:5173` or next available port).

---

### Option B: Run Services Manually (Separate Terminals)
If you prefer running services in separate terminal windows:

1.  **Start MongoDB Server**:
    Make sure your local MongoDB instance is started.
2.  **Start Backend Server**:
    ```bash
    cd server
    npm run dev
    ```
    This runs on `http://localhost:5000`.
3.  **Start Frontend Client**:
    ```bash
    cd client
    npm run dev
    ```
    This runs on `http://localhost:5173`.

---

## 🗃️ Database Seeding & Credentials

When the backend server starts for the first time, if it detects no users or projects in the MongoDB database, it will automatically seed default accounts and sample projects.

Here are the pre-configured accounts you can use to sign in:

| Role | Email | Password |
| :--- | :--- | :--- |
| **System Administrator** | `admin@example.com` | `password123` |
| **Mentor / Supervisor** | `mentor@example.com` | `password123` |
| **Student** | `student@example.com` | `password123` |
| **Company Administrator** | `company@example.com` | `password123` |

---

## 📦 Dependencies Reference

Here are the packages installed in the project, categorised by folder:

### 1. Root / Orchestrator Folder Dependencies
*   No standard runtime dependencies are in the root itself; it uses native Node.js core modules (`child_process`, `fs`, `net`, `path`) to orchestrate startup via [scripts/dev.js](file:///c:/Users/naruj/OneDrive/Documents/Internship%20Management%20System/scripts/dev.js).

### 2. Backend Server (`server/package.json`)
*   `express`: Core web application framework.
*   `mongoose` & `mongodb`: Object data modeling (ODM) and driver for MongoDB.
*   `jsonwebtoken`: For creating and verifying JWT authentication tokens.
*   `bcryptjs`: For hashing passwords.
*   `cors`: Enable Cross-Origin Resource Sharing.
*   `dotenv`: Loads environment variables from the `.env` file.
*   `express-validator`: Middleware to validate user input.
*   `helmet`: Secures Express apps by setting various HTTP headers.
*   `morgan`: HTTP request logger middleware.
*   `multer`: Middleware for handling `multipart/form-data` (used for uploading files).
*   `razorpay`: Official SDK for Razorpay payment integration.
*   *DevDependencies*:
    *   `nodemon`: Monitors changes in your source files and restarts the server automatically.

### 3. Frontend Client (`client/package.json`)
*   `react` & `react-dom`: UI library.
*   `react-router-dom`: Declarative routing for React single-page apps.
*   `axios`: Promise-based HTTP client for making API requests to the backend.
*   `lucide-react`: Clean, consistent SVG icons.
*   `framer-motion`: Animation library for smooth hover and transitions.
*   `jspdf` & `jspdf-autotable`: For generating and exporting PDF files (e.g., certificates, reports).
*   `@vitejs/plugin-react`: Standard Vite plugin for React fast-refresh.
*   *DevDependencies*:
    *   `vite`: Next-generation build tool and dev server.
    *   `tailwindcss`, `postcss`, `autoprefixer`: Modern utility-first CSS framework configuration.
