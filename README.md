# Prayansh Agrawal — Portfolio Website

A responsive, static personal portfolio website built with HTML, CSS and vanilla JavaScript.

## Files
- `index.html` — page content and metadata
- `style.css` — responsive visual design
- `script.js` — mobile navigation and current year
- `assets/Prayansh_Agrawal_Resume.pdf` — downloadable resume

## Preview locally
Open `index.html` in a browser. No build tools or dependencies are required.

## Publish with Cloudflare Pages (recommended)
1. Extract this ZIP.
2. Create a GitHub repository (for example `prayansh-portfolio`) and upload the *contents* of this folder. Make sure `index.html` is at the repository root.
3. Sign in to Cloudflare and open Workers & Pages.
4. Choose Create application / Pages, then import the GitHub repository.
5. Select the `main` production branch.
6. For this plain static site, leave the build command empty and set the build output directory to `/` (or the repository root, as requested by the dashboard).
7. Save and deploy. Cloudflare will provide a `*.pages.dev` URL.
8. Test the website on mobile and desktop, especially the resume download and contact links.

Alternative: Cloudflare Pages Direct Upload supports uploading a ZIP or folder through the dashboard. If you choose Direct Upload, note that Cloudflare says you cannot later switch that same project to Git integration; create a Git-integrated project if you want automatic deploys when pushing updates.

## Alternative: Netlify
1. Push the folder to GitHub.
2. In Netlify, choose Add new project → Import an existing project.
3. Connect GitHub and select the repository.
4. Leave build command empty; publish directory is the repository root (`.`).
5. Publish. Netlify will provide a `*.netlify.app` URL and redeploy on future pushes.

## Before sharing with recruiters
- Verify your current city, title, dates, notice period and target locations.
- Confirm that all metrics and claims are accurate and approved for public use.
- Check whether you want your phone number publicly visible; remove it from `index.html` if not.
- Consider using a custom domain later (optional; the hosting subdomain is free).
- Keep the resume PDF updated whenever your experience changes.

## Editing content
Search in `index.html` for the text you want to change. The website has no backend and no contact form; the email button opens the visitor's email app.
