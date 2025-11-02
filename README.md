# 🌐 Gaffar Thinks

A modern web app for uploading and sharing **images & videos**, featuring **custom email verification** and **Cloudinary storage**.

---

## ⚙️ Features
✅ User signup, email verification (via Gmail App Password)  
✅ Upload images or videos to Cloudinary  
✅ Live gallery view  
✅ Built with Node.js, Express, and Cloudinary SDK  

---

## 📱 Deploy from Mobile (Render.com)

### 1️⃣ Extract ZIP
Unzip this folder using **ZArchiver** or **Files by Google**.

### 2️⃣ Upload to GitHub
- Visit [https://github.com/new](https://github.com/new)
- Create repo named `gaffar-thinks`
- Upload all files (enable “Desktop site” mode if using mobile browser).

### 3️⃣ Deploy on Render
- Visit [https://render.com](https://render.com)
- Sign in with GitHub → Create **New Web Service**
- Select your `gaffar-thinks` repo

**Build Command:** `npm install`  
**Start Command:** `npm start`

### 4️⃣ Add Environment Variables
```
EMAIL_USER=magaffar2007@gmail.com
EMAIL_PASS=your_gmail_app_password_here
CLOUDINARY_URL=cloudinary://<your_api_key>:<your_api_secret>@dgcb8fv4p
PORT=3000
```

> ⚠️ Use your Gmail **App Password**, not your actual Gmail password.  
> Get it from: Google Account → Security → App Passwords

### 5️⃣ Deploy 🚀
Wait 1–3 minutes and you’ll get a live link like:
```
https://gaffar-thinks.onrender.com
```

---

## 🧩 Local Setup (Optional)
If you run this locally:
```bash
npm install
npm start
```
Then open [http://localhost:3000](http://localhost:3000)

---

## 🛡️ Security Note
Never upload your real `.env` file to GitHub.  
Keep your API keys and email passwords private!

---

© 2025 Gaffar Thinks — Created with ❤️
