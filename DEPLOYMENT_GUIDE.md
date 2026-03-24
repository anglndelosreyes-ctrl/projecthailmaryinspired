# 🚀 Complete Vercel Deployment Guide

## What You Have Now

✅ `index.html` — Your beautiful portfolio
✅ `package.json` — Node.js configuration
✅ `vercel.json` — Vercel deployment config
✅ `.gitignore` — Git ignore rules
✅ `.npmrc` — NPM configuration
✅ `README.md` — Documentation

---

## Step-by-Step Deployment (Fix for 500 Error)

### **Step 1: Prepare Your Files**

1. Rename `portfolio.html` to `index.html`
2. Place all these files in your project folder:
   ```
   your-portfolio-folder/
   ├── index.html          ← Your portfolio (renamed)
   ├── package.json        ← Downloaded
   ├── vercel.json         ← Downloaded
   ├── .gitignore          ← Downloaded
   ├── .npmrc              ← Downloaded
   └── README.md           ← Downloaded
   ```

### **Step 2: Create GitHub Repository**

1. **Go to [GitHub.com](https://github.com)**
2. **Click "New"** (top left, or go to github.com/new)
3. **Repository name:** `angeline-portfolio` (or any name)
4. **Description:** "Angeline Delos Reyes - Interactive Portfolio"
5. **Public** (so Vercel can access it)
6. **DO NOT** initialize with README (you already have one)
7. **Click "Create repository"**

### **Step 3: Push Code to GitHub**

1. **Open Terminal/Command Prompt** in your project folder
2. **Run these commands:**
   ```bash
   # Initialize git
   git init
   
   # Add all files
   git add .
   
   # Create commit
   git commit -m "Initial portfolio - Angeline Delos Reyes"
   
   # Add GitHub as remote (replace YOUR_USERNAME and angeline-portfolio)
   git remote add origin https://github.com/YOUR_USERNAME/angeline-portfolio.git
   
   # Push to GitHub
   git branch -M main
   git push -u origin main
   ```

3. **Refresh GitHub page** — Your files should now be there ✅

### **Step 4: Deploy to Vercel**

#### **Option A: Via Vercel Dashboard (Easiest)**

1. **Go to [Vercel.com](https://vercel.com)**
2. **Sign in** (or create account with GitHub)
3. **Click "Add New" → "Project"**
4. **Import your GitHub repository**
   - Search for "angeline-portfolio"
   - Click "Import"
5. **Configure Project**
   - Framework Preset: `Other` (or `HTML`)
   - Root Directory: `./` (just dot slash)
   - Build Command: Leave empty or `npm run build`
   - Output Directory: `./` (just dot slash)
6. **Click "Deploy"**
7. **Wait 1-2 minutes** ⏳
8. **Done!** You'll get a URL like `angeline-portfolio-xxx.vercel.app` 🎉

#### **Option B: Via Vercel CLI**

1. **Install Vercel CLI**
   ```bash
   npm install -g vercel
   ```

2. **Deploy**
   ```bash
   vercel
   ```
   - Choose "Y" to continue
   - Set project name: `angeline-portfolio`
   - Set directory: `./`
   - Choose "Y" to override settings
   - Choose "Y" for production

3. **Done!** Get your live URL ✅

---

## 🔧 If You Still Get 500 Error

### **Check These:**

1. **Vercel Dashboard → Your Project → Deployments**
   - Click the failed deployment
   - Go to "Build Logs" tab
   - Look for error messages
   - Screenshot the error

2. **Common Issues & Fixes:**

   | Error | Fix |
   |-------|-----|
   | `FUNCTION_INVOCATION_FAILED` | Make sure `vercel.json` exists |
   | `Cannot find index.html` | Rename `portfolio.html` to `index.html` |
   | `Missing package.json` | Download and add `package.json` to root |
   | `node_modules not found` | Delete `node_modules` folder locally, push to GitHub again |

3. **Force Redeploy**
   ```bash
   vercel --prod --force
   ```

4. **Clear Vercel Cache**
   - Go to Vercel Dashboard
   - Click Project Settings
   - Go to "Git"
   - Click "Disconnect Project"
   - Reconnect it

---

## ✅ Success Checklist

Before deploying, make sure you have:

- ☑️ `index.html` (renamed from portfolio.html)
- ☑️ `package.json` (in root folder)
- ☑️ `vercel.json` (in root folder)
- ☑️ `.gitignore` (in root folder)
- ☑️ GitHub account created
- ☑️ Code pushed to GitHub
- ☑️ Vercel account created (linked to GitHub)

---

## 🌐 After Deployment

### **Your Portfolio is Now Live!**

- **URL:** `https://angeline-portfolio.vercel.app` (or custom domain)
- **Visitors can see:** Your beautiful portfolio
- **You can:** Share the link anywhere

### **Update Your Portfolio**

Just make changes and push to GitHub:
```bash
# Make changes to index.html
git add .
git commit -m "Update portfolio - add new project"
git push origin main
```

Vercel will auto-deploy automatically! ✨

---

## 🎨 Customization

### **Change Your Domain**

1. Go to Vercel Dashboard
2. Click your project
3. Go to "Settings" → "Domains"
4. Add custom domain (requires DNS setup)

### **Add Environment Variables**

1. Go to "Settings" → "Environment Variables"
2. Add key-value pairs
3. Redeploy

### **Enable Analytics**

1. Go to "Settings" → "Analytics"
2. Turn on web analytics
3. View real-time visits

---

## 📞 Need Help?

- **Vercel Docs:** https://vercel.com/docs
- **GitHub Docs:** https://docs.github.com
- **Check Browser Console:** F12 → Console tab (look for errors)
- **Vercel Community:** https://github.com/vercel/next.js/discussions

---

**You've got this! 🚀 Your portfolio is about to go live!**
