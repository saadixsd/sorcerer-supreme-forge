# Push to GitHub

## 1. Create the repo on GitHub

1. Go to **https://github.com/new**
2. Repository name: **sorcerer-supreme-forge**
3. Description: `Hand-tracking 3D forge (Dr. Strange style) – Three.js + MediaPipe`
4. Choose **Public**, leave "Add a README" **unchecked**
5. Click **Create repository**

## 2. Add your HTML file (if needed)

If `dr_strange.html` is in this folder but not yet in git:

```bash
cd "/Users/saadkashif/Documents/Documents - Saad's MacBook Pro/html"
git add dr_strange.html
git commit -m "Add dr_strange.html"
```

## 3. Add remote and push

Run (replace `sorcerer-supreme-forge` if you used a different repo name):

```bash
cd "/Users/saadkashif/Documents/Documents - Saad's MacBook Pro/html"
git remote add origin https://github.com/saadixsd/sorcerer-supreme-forge.git
git branch -M main
git push -u origin main
```

If you use SSH:

```bash
git remote add origin git@github.com:saadixsd/sorcerer-supreme-forge.git
git push -u origin main
```

Done. Repo will be at: **https://github.com/saadixsd/sorcerer-supreme-forge**
