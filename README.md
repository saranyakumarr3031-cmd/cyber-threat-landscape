# CyberAware — Cyber Threat Landscape Brief

A responsive 10-page cybersecurity awareness website built with React, Vite, React Router and Lucide icons.

## Pages
1. Home
2. About + two-page Cyber Threat Landscape Brief
3. Phishing
4. Malware & ransomware
5. Password & account attacks
6. Social engineering & scams
7. Data breaches & privacy
8. Protection guide + interactive knowledge check
9. Real-world case studies with public sources
10. Printable / downloadable awareness poster (SVG)

## Run locally
Requirements: Node.js 18+ and npm.

```bash
npm install
npm run dev
```
Open the local URL printed by Vite.

## Production build
```bash
npm run build
npm run preview
```

## Push to GitHub
1. Create a new empty repository on GitHub.
2. Extract this ZIP and open a terminal in the project folder.
3. Run:

```bash
git init
git add .
git commit -m "Build CyberAware cybersecurity website"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git push -u origin main
```

Replace the remote URL with your repository URL.

## Deploy on Render
1. Sign in to Render and choose **New → Static Site**.
2. Connect the GitHub repository.
3. Set **Build Command** to `npm install && npm run build`.
4. Set **Publish Directory** to `dist`.
5. Click **Create Static Site**.

The included `render.yaml` provides the same configuration. The rewrite rule sends client-side routes to `index.html`, so refreshing a nested page works.

## Notes
- Content is educational and not a substitute for an organization's incident-response plan.
- Case study links point to public primary or reputable industry sources. Read the source for full context.
- The awareness poster is available at `/poster.svg` and from the Poster page.
