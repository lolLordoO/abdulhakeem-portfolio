
Abdul Hakeem — React + Vite Portfolio
------------------------------------

Contents:
- package.json (scripts: dev, build, preview)
- vite.config.js
- tailwind.config.cjs
- src/
  - main.jsx
  - index.css
  - Portfolio.jsx  <-- your exact component (place to edit)
- index.html

Goal: deploy this project to Netlify and set the free site subdomain to abdulhakeem.netlify.app

Option A — Deploy via GitHub (recommended; Netlify will build the app automatically)
1. Create a new GitHub repository (e.g., abdulhakeem-portfolio).
2. Upload the contents of this folder to the repo (you can drag-and-drop files in GitHub web UI).
3. Sign in to Netlify and choose 'New site from Git' -> GitHub -> select the repo.
4. In the Netlify deploy settings set:
   - Build command: npm run build
   - Publish directory: dist
5. In 'Site settings' on Netlify, set the site name to 'abdulhakeem' (Netlify will attempt to allocate abdulhakeem.netlify.app).
6. Deploy. Netlify will run a build and publish the site. If the site name is taken, try abdul-hakeem or abdulhakeem-portfolio.

Option B — If you prefer not to use GitHub
Netlify requires a built site for drag-and-drop. To produce a built site:
1. Run locally: npm install && npm run build
2. Compress the generated 'dist' folder into a ZIP.
3. Go to https://app.netlify.com/drop and drag the ZIP. Netlify will publish a site.

Notes:
- This project uses lucide-react and Tailwind. Netlify will run npm to install dependencies during build.
- If you cannot run npm locally, follow Option A with GitHub and Netlify; Netlify performs the build for you.
- To use the exact component without Tailwind, you can convert classes to inline CSS in Portfolio.jsx.

If you want, I can:
- Produce a built ZIP (dist) for you to drag-and-drop (requires me to run npm which I can't here without internet).
- Produce a plain static site (non-React) that matches behavior (already created if needed).

Site name request: abdulhakeem.netlify.app
- Netlify will accept this name if available. If it's taken, Netlify will show an error and request a different name.
