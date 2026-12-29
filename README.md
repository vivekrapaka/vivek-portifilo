# Vivek Rapaka — Developer Portfolio

A responsive React + Vite portfolio website with a dark developer-focused visual style.

## Run locally
1. Install Node.js 18+.
2. Extract this project.
3. Run:

```bash
npm install
npm run dev
```

Open the local URL printed by Vite.

## Build
```bash
npm run build
npm run preview
```

## Deploy to GitHub + Render
1. Create a new GitHub repository, for example `vivek-rapaka-portfolio`.
2. Upload/push the contents of this folder to the repository root.
3. In Render, choose **New → Static Site** and connect that GitHub repository.
4. Set:
   - Build command: `npm install && npm run build`
   - Publish directory: `dist`
5. Deploy. `render.yaml` is also included for Blueprint-based setup.

## Personalize before publishing
Open `src/config.js` and update:
- Email address
- LinkedIn and GitHub URLs
- Resume file name (place your PDF in `public/`)
- Any dates, job titles, and project details that need confirmation

The site deliberately avoids publishing guessed contact details, employment dates, or unverified metrics.
