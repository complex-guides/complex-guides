# Complex Customer Guides — GitHub Pages

Static guides site for **Perm Unban** & **Temp Unban**.

## Live URL (after deploy)

```
https://TU-USUARIO.github.io/complex-guides/
```

Replace `TU-USUARIO` with your GitHub username.

---

## Deploy to GitHub Pages (5 min)

### 1. Create repo on GitHub

- Name: `complex-guides` (or any name)
- Public repo

### 2. Upload this folder

```bash
cd complex-guides
git init
git add .
git commit -m "Complex customer guides site"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/complex-guides.git
git push -u origin main
```

Or drag & drop files in GitHub web UI.

### 3. Enable Pages

1. Repo → **Settings** → **Pages**
2. **Source:** Deploy from branch
3. **Branch:** `main` → folder `/ (root)` → **Save**
4. Wait 1–2 min → your site is live

---

## Edit content

1. Change text in `build.py` (page content)
2. Change look in `style.css`
3. Run:

```bash
python build.py
```

4. `git add . && git commit -m "update guides" && git push`

GitHub Pages auto-updates.

---

## Files

| File | Purpose |
|------|---------|
| `index.html` | Home (generated) |
| `*.html` | Guide pages (generated) |
| `style.css` | All styling |
| `main.js` | Mobile menu |
| `build.py` | Regenerates HTML |
| `img/` | Images |
| `.nojekyll` | Fixes GitHub Pages routing |

---

## Custom domain (optional)

Add `CNAME` file with your domain, then configure DNS on your registrar.

---

Store: [complex.mykomerza.com](https://complex.mykomerza.com/)
