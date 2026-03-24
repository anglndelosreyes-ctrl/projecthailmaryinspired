# 📋 Quick Reference Card

## Essential Files Checklist

```
✅ index.html              (Main portfolio - rename from portfolio.html)
✅ package.json            (Node.js config)
✅ vercel.json             (Vercel deployment config)
✅ .gitignore              (Git ignore rules)
✅ .npmrc                  (NPM config)
✅ README.md               (Documentation)
```

## Quick Commands

### **Local Setup**
```bash
npm install              # Install dependencies (first time)
npm run dev              # Run local server (http://localhost:3000)
npm run build            # Build project
```

### **GitHub Push**
```bash
git init                 # First time only
git add .                # Stage all files
git commit -m "message"  # Create commit
git push origin main     # Push to GitHub
```

### **Vercel Deploy**
```bash
npm install -g vercel    # Install Vercel CLI (first time)
vercel                   # Deploy to Vercel
vercel --prod            # Deploy to production
```

## File Renaming

**IMPORTANT:** Rename your portfolio file!
- ❌ `portfolio.html`
- ✅ `index.html`

## If 500 Error Occurs

1. Check `vercel.json` exists ✅
2. Check `package.json` exists ✅
3. Check `index.html` exists ✅
4. Go to Vercel Dashboard
5. Click your project → Deployments → Failed deployment
6. Click "Logs" tab
7. Read the error message
8. Fix it
9. Redeploy: `git push origin main`

## Deployment Checklist

- [ ] All files created (6 files total)
- [ ] index.html renamed from portfolio.html
- [ ] GitHub repository created
- [ ] Code pushed to GitHub
- [ ] Vercel connected to GitHub
- [ ] Project imported to Vercel
- [ ] Deployment successful (no 500 error)
- [ ] Site accessible at vercel URL

## File Contents Summary

| File | Purpose |
|------|---------|
| `index.html` | Your portfolio website |
| `package.json` | Tells Vercel it's a Node project, defines scripts |
| `vercel.json` | Vercel deployment configuration |
| `.gitignore` | Prevents tracking unwanted files |
| `.npmrc` | NPM package manager config |
| `README.md` | Project documentation |

## Vercel.json Explanation

```json
{
  "buildCommand": "npm run build",      // How to build (just echoes for static)
  "outputDirectory": ".",                // Where are the files (current folder)
  "framework": null,                     // No framework (static HTML)
  "cleanUrls": true                      // Remove .html from URLs
}
```

## Package.json Explanation

```json
{
  "name": "angeline-delos-reyes-portfolio",    // Project name
  "version": "1.0.0",                          // Version number
  "scripts": {
    "build": "echo 'Static portfolio...'",     // Build command
    "dev": "python3 -m http.server 3000..."    // Dev server command
  },
  "engines": {
    "node": ">=18.0.0"                         // Requires Node 18 or higher
  }
}
```

## Troubleshooting Quick Links

- **Vercel Status:** https://vercel.com/status
- **Vercel Docs:** https://vercel.com/docs
- **GitHub Docs:** https://docs.github.com
- **Browser Dev Tools:** Press F12 → Console

## Your URLs After Deployment

- **GitHub Repo:** `https://github.com/YOUR_USERNAME/angeline-portfolio`
- **Live Portfolio:** `https://angeline-portfolio.vercel.app`
- **Vercel Dashboard:** `https://vercel.com/dashboard`

---

**Remember:** All files must be in the same root folder!

```
📁 angeline-portfolio/
   ├── 📄 index.html
   ├── 📄 package.json
   ├── 📄 vercel.json
   ├── 📄 .gitignore
   ├── 📄 .npmrc
   └── 📄 README.md
```

This folder gets pushed to GitHub and deployed by Vercel. ✨
