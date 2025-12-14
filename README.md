# FlowPilot 🚀

A **production-grade SaaS Project Management & Client Portal** built using a modern full-stack setup.

FlowPilot is designed to demonstrate **real-world engineering practices** used in startups and agencies, making it ideal for **internship preparation and freelancing**.

---

## ✨ Features

### 🔐 Authentication & Authorization

* Email + Google OAuth using **NextAuth.js**
* Role-based access control (Admin, Team Member, Client)
* Protected routes using Next.js middleware

### 📁 Project & Task Management

* Create and manage projects
* Task creation, assignment, and status tracking
* Comment system for collaboration

### 👥 Client Portal

* Read-only access for clients
* View project progress and tasks
* Upload and download shared files

### 📤 File Uploads

* Secure file uploads using **UploadThing / Cloudinary**
* Attachments for tasks and comments
* Profile image uploads

### ⚡ Performance & Security

* Server-state caching with **TanStack Query**
* API rate limiting & caching using **Upstash Redis**

### 🎨 UI & UX

* Responsive UI using **Tailwind CSS** and **shadcn/ui**
* Smooth animations with **Framer Motion**
* Accessible, clean dashboard layout

### 🧠 State Management

* **Zustand** for local UI state (modals, sidebar, theme)
* **TanStack Query** for server state (projects, tasks, users)

### 🚢 DevOps & Deployment

* Dockerized application
* CI/CD pipeline with **GitHub Actions**
* Environment-based configuration

---

## 🛠 Tech Stack

* **Frontend:** Next.js (App Router), React, TypeScript
* **Backend:** Next.js API Routes, MongoDB, Mongoose
* **Auth:** NextAuth.js
* **State:** Zustand, TanStack Query
* **Forms:** React Hook Form, Zod
* **UI:** Tailwind CSS, shadcn/ui, Framer Motion
* **Uploads:** UploadThing / Cloudinary
* **Cache & Rate Limiting:** Upstash Redis
* **DevOps:** Docker, GitHub Actions

---

## 📂 Project Structure

```txt
app/
 ├─ api/            # Backend APIs
 ├─ (auth)/         # Auth routes
 ├─ dashboard/      # Main app UI
 ├─ client/         # Client portal
lib/                # Utilities (db, auth, redis)
models/             # Mongoose schemas
hooks/              # React Query hooks
store/              # Zustand stores
components/         # Reusable UI components
```

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/flowpilot.git
cd flowpilot
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Setup Environment Variables

Create a `.env.local` file based on `.env.example`.

### 4. Run the Development Server

```bash
npm run dev
```

---

## 📈 Learning Outcomes

* Building a real-world SaaS with Next.js
* Clean separation of server & client state
* Auth, RBAC, caching, and performance optimization
* Production-ready project structure

---

## 📄 License

MIT License

---

## 👨‍💻 Author

**Anshumaan Mishra**
B.Tech IT @ KIET Group of Institutions
GitHub: [https://github.com/anshumaan69](https://github.com/anshumaan69)
