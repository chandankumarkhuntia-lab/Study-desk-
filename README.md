# Study Desk — AI/ML + University Core Planner (Web App)

A responsive, premium-white, offline-first Progressive Web App for laptop and Android. Built with plain HTML, CSS and JavaScript; no build tools or API keys are needed.

## Run on a laptop

1. Extract this folder.
2. Open a terminal in this folder.
3. Run `python -m http.server 8000`.
4. Open `http://localhost:8000` in Chrome or Edge.

## Use on Android and laptop through one website

To use the same app URL on both devices, publish this folder to a static HTTPS host. GitHub Pages is free for public repositories:

1. Create a new GitHub repository (for example `study-desk`).
2. Upload the **contents of this folder** to the repository root (including `.github/workflows/deploy.yml` and `.nojekyll`).
3. Ensure the default branch is named `main`.
4. Open the repository's **Settings → Pages** and select **GitHub Actions** as the build/deployment source if it is not selected automatically.
5. Open the **Actions** tab and wait for **Deploy Study Desk PWA to GitHub Pages** to finish successfully.
6. GitHub will show the website URL under **Settings → Pages**. Open that same URL on your laptop and Android phone.

On Android Chrome: open the website → browser menu (⋮) → **Install app** or **Add to Home screen**.
On laptop Chrome/Edge: open the website → use the install icon in the address bar, or browser menu → **Install Study Desk**.

## Important: data across devices

The app saves study tasks, progress, resources and projects in the browser on each device. PDF/file attachments are stored in that browser's IndexedDB. This version has **no login or cloud database**, so data entered on the laptop does not automatically appear on Android. Use **Settings & Backup → Download backup** on one device, then **Restore backup** on the other to transfer data. A shared online account/database can be added as a separate next development step.

## Saving and opening course video links

1. Open a subject from **AI/ML Roadmap** or **University Core**.
2. Choose **＋ Save link / note** or **Add resource**.
3. Enter a title, choose **Video Lecture**, and paste the video URL. Links such as `www.youtube.com/...` are automatically saved with `https://`.
4. Press **Save resource**. Reopen that subject to use **Open lecture / link**, or open **Resources** to use **Open link ↗**.
5. If you attach a file as well as a URL, the app shows separate **Open link** and **Open file** actions.

The link opens in a new browser tab. Make sure the device is connected to the internet and that the video provider allows playback in your browser.

## Included

- 12 AI/ML stages and 70+ subject entries.
- Sambalpur University B.Sc. Computer Science NEP-2020 core curriculum and option paths based on the supplied syllabus.
- Topic progress checklists, date-wise tasks and course scheduling.
- Monthly calendar and daily study dashboard.
- Video links, PDF notes, references, datasets and project tracking.
- JSON backup/restore including attached files.
- Offline app shell after first successful online load.

## Local storage note

Browser storage is device- and browser-profile-specific. Export backups regularly, especially before clearing browser data or changing devices. Storage quotas vary by browser.
