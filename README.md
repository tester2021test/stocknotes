# 📈 StockMind Pro — Enhanced Trading Journal

Single-file GitHub Pages app with Firebase Auth + Firestore + Storage.

---

## 🆕 What's New in Pro

| Feature | Details |
|---|---|
| 💰 Trade Numbers | Entry/Exit price, Quantity, Brokerage — auto-calculates P&L + R:R live |
| 📷 Screenshots | Upload chart screenshots per trade (Firebase Storage) |
| 📊 Analytics Tab | 5 charts: Cumulative P&L, Win/Loss donut, Best/Worst tickers, Emotion vs Outcome, R:R distribution |
| 📅 Calendar Tab | Monthly trade calendar — color coded by win/loss, click any day for details |
| 🤖 AI Review Tab | Claude AI analyzes your mistakes and gives a personalized coaching report |
| 📅 Weekly Reminder | Banner prompts weekly review after 7+ days of inactivity |

---

## 🚀 Setup (15 Minutes)

### 1 — Create Firebase Project
Go to console.firebase.google.com → Add project

### 2 — Enable Google Auth
Authentication → Sign-in method → Google → Enable → Save

### 3 — Create Firestore Database
Firestore → Create database → Production mode → your region

Paste these Security Rules:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /entries/{id} {
      allow read, write: if request.auth != null && request.auth.uid == resource.data.uid;
      allow create: if request.auth != null && request.resource.data.uid == request.auth.uid;
    }
    match /users/{uid} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }
  }
}
```

### 4 — Enable Firebase Storage (for screenshots)
Storage → Get started → Production mode → your region

Paste these Storage Rules:
```
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /users/{uid}/{allPaths=**} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }
  }
}
```

### 5 — Get Firebase Config
Project Settings (gear icon) → Your apps → Web → Register → Copy config

### 6 — Replace Config in index.html
Find and replace all 6 values in the firebaseConfig block at the top.

### 7 — Add GitHub Pages to Firebase Auth
Authentication → Settings → Authorized domains → Add YOUR_USERNAME.github.io

### 8 — Deploy to GitHub Pages
```bash
git init
git add index.html README.md
git commit -m "StockMind Pro"
git remote add origin https://github.com/YOUR_USERNAME/stockmind.git
git push -u origin main
```
Then: Repo Settings → Pages → Branch: main → / (root) → Save

---

## 🤖 AI Review Setup
1. Get an Anthropic API key at console.anthropic.com
2. In the app → AI Review tab → paste your key → Save Key
3. Log at least 2-3 mistakes first, then click Analyze My Mistakes
