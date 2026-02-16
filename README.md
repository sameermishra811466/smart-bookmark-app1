# 🔖 Smart Bookmark App

A simple full-stack bookmark manager built with Next.js and Supabase that allows users to securely save and manage their personal bookmarks with real-time updates.

---

## 🌐 Live Demo
(Add your Vercel URL here after deployment)

---

## ✨ Features

✅ Google OAuth authentication (no email/password)  
✅ Add bookmarks (title + URL)  
✅ Delete bookmarks  
✅ Private bookmarks per user (Row Level Security)  
✅ Real-time updates across tabs  
✅ Logout functionality  

---

## 🧰 Tech Stack

- **Frontend:** Next.js (App Router) + Tailwind CSS  
- **Backend:** Supabase (Auth, Database, Realtime)  
- **Deployment:** Vercel  

---

## 🏗️ Architecture Overview

User → Google OAuth → Supabase Auth → Database (RLS secured) → Realtime sync → Next.js UI  

---

## 🚧 Challenges Faced & Solutions

### 1️⃣ OAuth Redirect Issues  
Faced redirect errors after login. Fixed by configuring correct redirect URLs in Supabase Auth settings.

### 2️⃣ Row Level Security (RLS)  
Initially bookmarks were visible to all users. Solved by creating policies to restrict access using `auth.uid()`.

### 3️⃣ Session Handling  
User session was not detected after login. Fixed by using `supabase.auth.getUser()` to manage login state.

### 4️⃣ Git Merge Conflicts  
Encountered merge conflicts while pushing to GitHub. Resolved by resetting and force pushing clean history.

---

## 🗄️ Database Schema

**bookmarks table**

- id (uuid)
- user_id (uuid)
- title (text)
- url (text)
- created_at (timestamp)

---

## 🧪 How to Run Locally

```bash
git clone <your-repo-url>
cd smart-bookmark-app
npm install
npm run dev
🔐 Environment Variables
Create .env.local and add:

NEXT_PUBLIC_SUPABASE_URL=your_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_publishable_key
📌 Assignment Requirements Checklist
✔ Google OAuth login
✔ Add bookmark
✔ Delete bookmark
✔ Private user data
✔ Real-time updates
✔ Deployed app
✔ Public GitHub repo
✔ README with challenges

👨‍💻 Author
Sameer Kumar Mishra

📄 License
This project is for educational purposes.


---

# 💾 Save file

Press:

CMD + S


---

# 📤 Push updated README

Run 👇

```bash
git add README.md
git commit -m "update readme"
git push
