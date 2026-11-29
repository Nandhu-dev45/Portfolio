# Nandhakumar B - Portfolio

Plain HTML, CSS and JavaScript. No build step, no dependencies.

## Folder structure

```
portfolio/
  index.html
  style.css
  script.js
  assets/
    resume.pdf      <- add your resume PDF here (exact name)
```

## Before you publish

1. Create a folder named `assets` inside `portfolio` and put your resume PDF in it as `resume.pdf`. The Download Resume buttons use this file.
2. In `index.html`, search for `your-username` (two places) and replace it with your GitHub username.

## Run locally

Double-click `index.html` to open it in your browser. Or, from the `portfolio` folder, run `python -m http.server 8000` and open http://localhost:8000.

## Upload to GitHub

1. Sign in at github.com and click **New repository**.
2. Name it `YOUR-USERNAME.github.io` (this gives the cleanest URL), set it to **Public**, and click **Create repository**.
3. Click **uploading an existing file**, drag in `index.html`, `style.css`, `script.js` and the `assets` folder (upload the contents of `portfolio`, not the folder itself), then click **Commit changes**.

## Enable GitHub Pages

1. Open the repository, then **Settings > Pages**.
2. Under **Build and deployment**, set Source to **Deploy from a branch**.
3. Choose branch `main` and folder `/ (root)`, then click **Save**.
4. Wait 1 to 2 minutes and refresh the page.

## Your public URL

- Repository named `YOUR-USERNAME.github.io`: `https://YOUR-USERNAME.github.io/`
- Any other repository name: `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`

Add this link to your LinkedIn profile and resume.
