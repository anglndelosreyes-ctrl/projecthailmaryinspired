# Angeline Delos Reyes — Portfolio

An interactive, space-themed portfolio website inspired by Project Hail Mary, featuring animated characters Grace and Rocky, dynamic starfield, and smooth scroll interactions.

## 🚀 Features

- **Interactive Character Scene** — Grace (astronaut) and Rocky (alien) dialogue animation at bottom
- **Dynamic Starfield** — Procedurally generated stars with parallax scrolling
- **Custom Cursor** — Animated cursor with hover effects
- **Smooth Animations** — Fade-up reveals, drift effects, blink animations
- **Responsive Design** — Works on desktop, tablet, and mobile
- **Modern Typography** — Custom fonts (Syne, Space Mono, DM Serif Display)
- **Project Showcase** — Interactive project cards with hover effects
- **Contact Section** — Social links and transmission frequency visualization

## 📁 Project Structure

```
angeline-portfolio/
├── index.html              # Main portfolio file (rename from portfolio.html)
├── package.json            # Node.js dependencies & scripts
├── vercel.json             # Vercel deployment configuration
├── .gitignore              # Git ignore rules
└── README.md               # This file
```

## 🛠️ Local Development

### Prerequisites
- Node.js 18+ (optional, for running dev server)
- Git
- GitHub account (for Vercel deployment)

### Setup

1. **Clone the repository** (or create a new one)
   ```bash
   git clone https://github.com/yourusername/angeline-portfolio.git
   cd angeline-portfolio
   ```

2. **Install dependencies** (minimal for static site)
   ```bash
   npm install
   ```

3. **Run locally**
   ```bash
   npm run dev
   # Opens at http://localhost:3000
   ```

4. **Build** (if needed)
   ```bash
   npm run build
   ```

## 📤 Deployment on Vercel

### Option 1: Using Vercel CLI (Recommended)

1. **Install Vercel CLI**
   ```bash
   npm install -g vercel
   ```

2. **Deploy**
   ```bash
   vercel
   ```
   - Follow the prompts
   - Choose your project name
   - Vercel will auto-detect it's a static site

3. **Done!** Your site is live 🎉

### Option 2: Using Vercel Dashboard

1. **Push to GitHub**
   ```bash
   git add .
   git commit -m "Initial portfolio commit"
   git push origin main
   ```

2. **Go to [Vercel.com](https://vercel.com)**
   - Click "Add New..." → "Project"
   - Import your GitHub repo
   - Click "Deploy"
   - Vercel will auto-detect configuration from `vercel.json`

### Option 3: Git Push Deploy

1. **Connect GitHub to Vercel** in project settings
2. **Push to GitHub**
   ```bash
   git push origin main
   ```
3. **Vercel auto-deploys** on every push

## 🔧 Configuration

### `vercel.json`
Controls how Vercel builds and serves your site:
- `buildCommand` — How to build (static, no build needed)
- `outputDirectory` — Where output files are
- `framework` — Set to `null` for static sites
- `cleanUrls` — Remove `.html` from URLs
- `trailingSlash` — Disable trailing slashes

### `package.json`
Defines scripts and metadata:
- `npm run build` — Build the project
- `npm run dev` — Local development server
- `npm run preview` — Preview server on port 8080
- `engines` — Specify Node.js version (18.x or higher)

## 📝 Customization

### Change Portfolio Content
Edit `index.html` — all content is in one file:
- Change name, title, bio
- Update project descriptions
- Modify skill cards
- Add/remove social links

### Customize Colors
In `<style>` section, modify CSS variables:
```css
:root {
  --void: #020408;           /* Dark background */
  --rocky: #00e5cc;          /* Teal/cyan accent */
  --astrophage: #ff6b1a;     /* Orange accent */
  --tau: #ffd97a;            /* Yellow accent */
  /* ... more colors */
}
```

### Update Navigation Links
Change the nav links in the `<nav>` section:
```html
<ul class="nav-links">
  <li><a href="#about">Log</a></li>
  <li><a href="#projects">Missions</a></li>
  <li><a href="#contact">Transmit</a></li>
</ul>
```

### Update Contact Links
Find the `.contact-links` section and update:
```html
<a href="mailto:your-email@example.com" class="contact-link">
  <!-- email icon --> Email
</a>
```

## 🐛 Troubleshooting

### **500 Error on Vercel?**
1. Make sure `package.json` exists in root
2. Make sure `vercel.json` exists in root
3. Check that `index.html` exists and is valid
4. Redeploy: `vercel --prod`
5. Check Vercel logs for more details

### **CSS/JS not loading?**
- Ensure all files are in the same directory
- Check browser console (F12) for 404 errors
- Clear cache: Ctrl+Shift+Delete (Chrome)

### **Animation not working?**
- Canvas animations require modern browser
- Check that JavaScript is enabled
- Try different browser

## 📊 Performance

- ⚡ **Instant load** — No build step required
- 🎨 **GPU accelerated** — Smooth animations
- 📱 **Mobile optimized** — Responsive CSS
- 🔄 **Cached** — Vercel CDN caching enabled

## 📄 License

MIT License — Feel free to modify and use for your own portfolio

## 💬 Support

- Check [Vercel Docs](https://vercel.com/docs)
- Check [MDN Web Docs](https://developer.mozilla.org)
- Review browser console (F12) for errors

---

**Built with intention · From the Philippines to Tau Ceti** 🚀
