# Deployment Guide

## Prerequisites
1. Install Git: https://git-scm.com/download/win
2. Install Node.js: https://nodejs.org/ (if not already installed)
3. Create a GitHub account: https://github.com/

## Steps to Deploy

### 1. Install gh-pages package
```bash
npm install --save-dev gh-pages
```

### 2. Update package.json
Replace `YOUR_USERNAME` and `YOUR_REPO_NAME` in the homepage field with your actual GitHub username and repository name.

Example:
```json
"homepage": "https://johndoe.github.io/portfolio"
```

### 3. Initialize Git Repository
```bash
git init
git add .
git commit -m "Initial commit: React portfolio website"
```

### 4. Create GitHub Repository
- Go to https://github.com/new
- Name your repository (e.g., "portfolio")
- Don't initialize with README
- Click "Create repository"

### 5. Link and Push to GitHub
```bash
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
git branch -M main
git push -u origin main
```

### 6. Deploy to GitHub Pages
```bash
npm run deploy
```

### 7. Enable GitHub Pages
- Go to your repository on GitHub
- Click "Settings" → "Pages"
- Source should be set to "gh-pages" branch
- Your site will be live at: https://YOUR_USERNAME.github.io/YOUR_REPO_NAME

## Future Updates
After making changes to your code:
```bash
git add .
git commit -m "Description of changes"
git push
npm run deploy
```

## Troubleshooting
- If `npm run deploy` fails, make sure you've updated the homepage URL in package.json
- If the site doesn't load, check GitHub Pages settings in your repository
- Clear browser cache if changes don't appear immediately
