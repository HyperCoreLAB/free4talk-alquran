# Al Quran (Tafsir & by Word) — Free4Talk App

A single-file Word-by-Word Quran, Tafsir, Mushaf, Audio Recitation, Planner, Topics, Library, and Habit Stats web app built for **Free4Talk** voice rooms.

## Free4Talk Submission Details
- **Name:** `Al Quran (Tafsir & by Word)`
- **Description:** `Read, listen, and study the Quran word-by-word with Tafsir, Mushaf mode, audio repetition, and live room sync inside Free4Talk.`
- **Endpoint:** `https://hypercorelab.github.io/free4talk-alquran/alquran` *(no trailing `/` — Free4Talk automatically appends `/index.html` and `/icon.png`)*

## Deploy to GitHub Pages
```bash
mkdir -p ~/free4talk-alquran
unzip -o ~/Downloads/free4talk-alquran.zip -d ~/free4talk-alquran
cd ~/free4talk-alquran
git init
git branch -M main
git add .
git commit -m "Al Quran (Tafsir & by Word) v1 for Free4Talk"
git remote add origin https://github.com/HyperCoreLAB/free4talk-alquran.git
git push -u origin main
```
Then enable **Settings → Pages → Deploy from branch (`main` / `/ (root)`)** in GitHub.
