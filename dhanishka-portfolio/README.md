# Dhanishka C K — Portfolio Website

A professional portfolio website built with pure HTML, CSS, and JavaScript — no frameworks or build tools required.

## 🚀 Run Locally in VS Code

### Option 1: Live Server (Recommended)

1. Open the project folder in VS Code:
   ```
   File → Open Folder → select `dhanishka-portfolio`
   ```

2. Install the **Live Server** extension:
   - Press `Ctrl+Shift+X` (or `Cmd+Shift+X` on Mac)
   - Search for **"Live Server"** by Ritwick Dey
   - Click Install

3. Right-click `index.html` in the Explorer panel → **"Open with Live Server"**

4. Your browser will open at `http://127.0.0.1:5500`

> Changes auto-refresh on save. ✨

---

### Option 2: Python HTTP Server (no extensions needed)

Open the terminal in VS Code (`Ctrl+` ` `) and run:

```bash
# Python 3
python -m http.server 5500

# Python 2 (if needed)
python -m SimpleHTTPServer 5500
```

Then open `http://localhost:5500` in your browser.

---

### Option 3: Node.js

```bash
npx serve .
```

Then open the URL shown in the terminal.

---

## 📁 Project Structure

```
dhanishka-portfolio/
├── index.html        ← Main page (all sections)
├── css/
│   └── style.css     ← All styles & design tokens
├── js/
│   └── main.js       ← Interactions (nav, typewriter, scroll reveal)
└── README.md
```

## 🎨 Customization

- **Colors & fonts**: Edit CSS variables at the top of `css/style.css` under `:root { ... }`
- **GitHub/LinkedIn links**: Search for `dhanishka1000` in `index.html` and replace with your actual URLs
- **Content**: All sections are in `index.html` — edit project descriptions, skills, etc. directly
- **Add profile photo**: Place a `photo.jpg` in the root folder and add an `<img>` tag in the hero section

## ✅ Features

- Dark, professional design with `#7c6aff` violet accent
- Animated typewriter hero text
- Scroll-reveal animations on all cards
- Sticky nav with mobile hamburger menu
- Responsive down to 320px
- Zero dependencies — pure HTML/CSS/JS
- `prefers-reduced-motion` respected
