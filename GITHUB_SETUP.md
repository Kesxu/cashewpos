# GitHub Repository Setup Guide

This guide will help you upload the CashewPOS project to GitHub.

## Prerequisites

1. **Install Git**
   - Windows: Download from [git-scm.com](https://git-scm.com/download/win)
   - Mac: `brew install git`
   - Linux: `sudo apt-get install git`

2. **Create GitHub Account**
   - Go to [github.com](https://github.com)
   - Sign up for a free account

## Step-by-Step Setup

### 1. Install Git (if not already installed)

Download and install Git from the official website. After installation, verify:

```bash
git --version
```

### 2. Configure Git

Open terminal/command prompt and run:

```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

### 3. Create a New Repository on GitHub

1. Go to [github.com](https://github.com)
2. Click the **+** icon in the top right
3. Select **New repository**
4. Fill in the details:
   - **Repository name**: `cashewpos`
   - **Description**: "Modern Restaurant POS System built with React"
   - **Visibility**: Public or Private (your choice)
   - **DO NOT** initialize with README (we already have one)
5. Click **Create repository**

### 4. Initialize Git in Your Project

Open terminal/command prompt in your project folder (`C:\final\1`):

```bash
# Initialize git repository
git init

# Add all files to staging
git add .

# Create first commit
git commit -m "Initial commit: CashewPOS v1.0.0"
```

### 5. Connect to GitHub Repository

Replace `yourusername` with your actual GitHub username:

```bash
# Add remote repository
git remote add origin https://github.com/yourusername/cashewpos.git

# Verify remote was added
git remote -v
```

### 6. Push to GitHub

```bash
# Push to main branch
git branch -M main
git push -u origin main
```

If prompted for credentials:
- **Username**: Your GitHub username
- **Password**: Use a Personal Access Token (not your password)

### 7. Create Personal Access Token (if needed)

1. Go to GitHub Settings → Developer settings → Personal access tokens → Tokens (classic)
2. Click **Generate new token (classic)**
3. Give it a name: "CashewPOS Development"
4. Select scopes: `repo` (full control of private repositories)
5. Click **Generate token**
6. **Copy the token** (you won't see it again!)
7. Use this token as your password when pushing

## Alternative: GitHub Desktop (Easier Method)

If you prefer a GUI:

1. **Download GitHub Desktop**
   - Go to [desktop.github.com](https://desktop.github.com)
   - Download and install

2. **Sign in to GitHub**
   - Open GitHub Desktop
   - Sign in with your GitHub account

3. **Add Repository**
   - File → Add Local Repository
   - Choose your project folder: `C:\final\1`
   - Click "create a repository" if prompted

4. **Publish to GitHub**
   - Click "Publish repository"
   - Choose name: `cashewpos`
   - Add description
   - Choose Public or Private
   - Click "Publish Repository"

## Verify Upload

1. Go to `https://github.com/yourusername/cashewpos`
2. You should see all your files
3. README.md should be displayed on the main page

## Future Updates

When you make changes to your code:

```bash
# Check what changed
git status

# Add all changes
git add .

# Commit with a message
git commit -m "Description of changes"

# Push to GitHub
git push
```

## Common Issues

### Issue: Git not recognized
**Solution**: Restart terminal after installing Git, or add Git to PATH

### Issue: Permission denied
**Solution**: Use Personal Access Token instead of password

### Issue: Repository already exists
**Solution**: Use `git remote set-url origin https://github.com/yourusername/cashewpos.git`

### Issue: Large files
**Solution**: Ensure `node_modules` and `dist` are in `.gitignore`

## Repository Settings (Optional)

After uploading, configure your repository:

1. **Add Topics**
   - Go to repository page
   - Click gear icon next to "About"
   - Add topics: `pos`, `restaurant`, `react`, `vite`, `tailwindcss`

2. **Enable Issues**
   - Settings → Features → Issues (check)

3. **Add Description**
   - "Modern Restaurant POS System with real-time kitchen display"

4. **Set Homepage**
   - Add your Vercel deployment URL

5. **Add Social Preview**
   - Settings → Social preview
   - Upload a screenshot of your app

## Branches (Optional)

Create a development branch:

```bash
# Create and switch to dev branch
git checkout -b development

# Push dev branch
git push -u origin development
```

## GitHub Actions (Optional)

Add automated testing and deployment:

Create `.github/workflows/deploy.yml`:

```yaml
name: Deploy to Vercel

on:
  push:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Deploy to Vercel
        uses: amondnet/vercel-action@v20
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.ORG_ID }}
          vercel-project-id: ${{ secrets.PROJECT_ID }}
```

## Need Help?

- GitHub Docs: [docs.github.com](https://docs.github.com)
- Git Tutorial: [git-scm.com/doc](https://git-scm.com/doc)
- Contact: Open an issue on GitHub

---

**Congratulations! Your project is now on GitHub! 🎉**
