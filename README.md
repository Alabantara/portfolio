# Ravishek Kumar — Personal Website

Source code for my personal portfolio website hosted on GitHub Pages.

---

## 📁 Repo Structure

```
<repo-name>/
├── index.html          # Main single-page website
├── cv.pdf              # CV (add your PDF here)
├── assets/
│   └── profile.jpg     # Profile photo
└── README.md           # This file
```

---

## ✏️ How to Customize

Open `index.html` and update any section as needed:

| Section | What to update |
|---|---|
| `<!-- ABOUT -->` | Bio, research interests, institution |
| `<!-- PROJECTS -->` | Project title, summary, tech tags, GitHub link |
| `<!-- EDUCATION -->` | Degrees, GPA, coursework, awards |
| `<!-- CONTACT -->` | Email, GitHub, LinkedIn |

---

## 🚀 Deploy to GitHub Pages

1. Create a new **Public** repository on GitHub (for example, `<your-username>.github.io` or `cs-portfolio`).
2. Upload `index.html`, `README.md`, `cv.pdf`, and the `assets/` folder (containing `profile.jpg`), or push via Git:

```bash
git init
git add .
git commit -m "Initial site"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

3. Go to **Settings → Pages → Build and deployment → Source: Deploy from a branch → `main` / `/ (root)`** and click **Save**.
4. Wait 1–2 minutes for GitHub Actions to finish building. Your live URL will appear under **Settings → Pages**.

---

## 🔄 Updating the Site

```bash
git add .
git commit -m "Update site"
git push
```

GitHub Pages rebuilds automatically on every push — no build step required.

---

## 🛠️ Built With

- Plain HTML
- [Tailwind CSS](https://tailwindcss.com/) via CDN
- [Inter](https://fonts.google.com/specimen/Inter) — Google Fonts
- [GitHub Pages](https://pages.github.com/)
