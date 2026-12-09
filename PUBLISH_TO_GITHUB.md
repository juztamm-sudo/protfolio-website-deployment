# Publish this portfolio to your GitHub repository

Repository: https://github.com/juztamm-sudo/protfolio-website-deployment

## Option A — GitHub website upload
1. Download and extract `Syed_Ayman_Portfolio_Source.zip`.
2. Open the extracted `Portfolio_Submission/ayman-portfolio/` folder.
3. In your GitHub repository, click **Add file → Upload files**.
4. Upload the contents of `ayman-portfolio` (not the folder itself): `index.html`, `styles.css`, `script.js`, `README.md`, `GOOGLE_AI_STUDIO_PROMPT.md`, `.gitignore`, and the `assets` folder containing the résumé PDF.
5. Commit directly to `main`.

## Option B — Git commands
Run these commands from the extracted `ayman-portfolio` directory:

```bash
git init
git add .
git commit -m "Add responsive portfolio website"
git branch -M main
git remote add origin https://github.com/juztamm-sudo/protfolio-website-deployment.git
git push -u origin main
```

If Git says `origin` already exists, run:

```bash
git remote set-url origin https://github.com/juztamm-sudo/protfolio-website-deployment.git
git push -u origin main
```

## Connect to Vercel
After the files are on GitHub, import `juztamm-sudo/protfolio-website-deployment` in Vercel. Select **Other** as the framework preset and leave the build command and output directory blank. The repository root contains `index.html`.

The current live Vercel site is already deployed separately at:
https://syed-ayman-portfolio-arsalan272007-9725.vercel.app
