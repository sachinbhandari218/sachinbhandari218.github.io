# Sachin Singh Bhandari — Developer Portfolio

This folder contains both:
1. **Portfolio Website** (`index.html`, `css/style.css`, `js/main.js`) — Ready for **GitHub Pages**.
2. **GitHub Profile README** (`profile-readme/README.md`) — Ready for your special profile repository `sachinbhandari218/sachinbhandari218`.

---

## 1. Preview the Website Locally

You can open `index.html` directly in any browser, or run a quick local static server from `D:\portfolio`:

```powershell
python -m http.server 8080
```

Then visit `http://localhost:8080`.

---

## 2. Publish Portfolio Website to GitHub Pages

1. On GitHub, create a new public repository named **`sachinbhandari218.github.io`** (this gives you the clean URL `https://sachinbhandari218.github.io/`).
2. From `D:\portfolio`, push this repository:

```powershell
C:\Users\lenovo\mingit\cmd\git.exe remote add origin https://github.com/sachinbhandari218/sachinbhandari218.github.io.git
C:\Users\lenovo\mingit\cmd\git.exe push -u origin main
```

3. In GitHub → **Settings → Pages**, verify source is set to `Deploy from a branch` (`main` / `/ (root)`).

---

## 3. Publish GitHub Profile README (`sachinbhandari218/sachinbhandari218`)

1. On GitHub, create a new public repository named **`sachinbhandari218`** (exact match with your GitHub username).
2. Copy the contents of `profile-readme/README.md` into the `README.md` of that repository and commit it. It will immediately appear on `https://github.com/sachinbhandari218`.
