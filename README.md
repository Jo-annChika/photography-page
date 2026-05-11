# 📷 Nature Photography Portfolio

A minimal, dark-themed photography portfolio built with pure HTML, CSS, and JavaScript. No frameworks, no build tools — just open the files and go.

**Live demo:** `https://YOUR-USERNAME.github.io/nature-portfolio`

---

## ✨ Features

- Masonry photo gallery with category filtering
- Smooth scroll animations
- Fully responsive (mobile, tablet, desktop)
- Dark, editorial aesthetic inspired by nature and film photography
- Zero dependencies — no npm, no build step

---

## 🚀 How to deploy on GitHub Pages

### Step 1 — Create a GitHub repository

1. Go to [github.com](https://github.com) and sign in
2. Click the **+** button → **New repository**
3. Name it `nature-portfolio` (or anything you like)
4. Leave it **Public**
5. Click **Create repository**

### Step 2 — Upload your files

**Option A — GitHub website (easiest):**
1. On your new repo page, click **uploading an existing file**
2. Drag and drop all the files from this folder:
   - `index.html`
   - `style.css`
   - `script.js`
   - `images/` folder (with your photos)
3. Click **Commit changes**

**Option B — Git command line:**
```bash
git init
git add .
git commit -m "Initial portfolio"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/nature-portfolio.git
git push -u origin main
```

### Step 3 — Enable GitHub Pages

1. Go to your repo → **Settings** → **Pages** (left sidebar)
2. Under **Source**, select **Deploy from a branch**
3. Choose **main** branch and **/ (root)** folder
4. Click **Save**

Your site will be live in 1–2 minutes at:
`https://YOUR-USERNAME.github.io/nature-portfolio`

---

## 🖼️ Adding your photos

### Folder structure
```
nature-portfolio/
├── index.html
├── style.css
├── script.js
└── images/
    ├── hero.jpg          ← optional hero background
    ├── portrait.jpg      ← your photo in the About section
    ├── sunset-1.jpg
    ├── winter-lake.jpg
    └── ...
```

### Adding a photo to the gallery

Open `index.html` and find the gallery section. Copy this block and paste it inside `<div class="masonry">`:

```html
<div class="photo-card" data-category="sunset">
  <img src="images/YOUR-PHOTO.jpg" alt="Describe the photo" loading="lazy" />
  <div class="photo-overlay">
    <div class="photo-label">Your Title</div>
    <div class="photo-sub">Category · Location</div>
  </div>
</div>
```

Change `data-category` to one of: `sunset`, `winter`, `sky`, `people`, `nature`
(or add your own category — just add a matching filter button in the `.categories` section).

### Tips for photos
- **Recommended formats:** JPG for photos, WebP for best compression
- **Recommended size:** 1200–1800px wide, compressed to under 500KB each
- **Vertical photos** look great in the masonry layout — mix portrait and landscape orientations

### Adding a hero background image
In `index.html`, after `<div class="hero-bg"></div>`, add:
```html
<img class="hero-img" src="images/hero.jpg" alt="" />
```
Then in `style.css`, find the commented-out `.hero-img` block and uncomment it.

---

## ✏️ Customizing text

Open `index.html` and look for these sections:

| What to change | Where to find it |
|---|---|
| Your name | `<div class="logo">Your Name</div>` and `<footer>` |
| Hero subtitle | `<p class="hero-sub">...` |
| About text | Two `<p class="about-body">` paragraphs |
| Your email | `href="mailto:your@email.com"` |
| Photo titles | `.photo-label` and `.photo-sub` inside each card |

---

## 🎨 Customizing colors

Open `style.css` and find the `:root` block at the top:

```css
:root {
  --bg:         #0d0d0b;   /* page background */
  --text:       #e8e4dc;   /* main text */
  --text-muted: #a09a8e;   /* secondary text */
  --accent:     #b5916a;   /* warm gold accent */
  --accent-lt:  #c4a882;   /* lighter accent */
}
```

---

## 📄 License

Free to use for personal portfolios. Enjoy!
