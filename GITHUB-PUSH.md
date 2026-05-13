# GitHub Push Instructions

## Step 1: Verify You Created the Repository on GitHub

1. Go to https://github.com/new
2. Create a repository named `rest-demo`
3. Do NOT initialize with README (we already have one)
4. Click **Create repository**

## Step 2: Copy Your Repository URL

After creating, you'll see a URL like:
```
https://github.com/YOUR_USERNAME/rest-demo.git
```

## Step 3: Push Your Code

Run these commands in your terminal:

```bash
cd "c:\Users\GANESH\Downloads\rest-demo (2)\rest-demo"

# Add remote repository (replace URL with your GitHub repo URL)
git remote add origin https://github.com/YOUR_USERNAME/rest-demo.git

# Verify remote was added
git remote -v

# Push to GitHub
git branch -M main
git push -u origin main
```

**Important: Replace `YOUR_USERNAME` with your actual GitHub username!**

## Step 4: Verify on GitHub

1. Go to your repository: `https://github.com/YOUR_USERNAME/rest-demo`
2. You should see all files and folders
3. Click on **Actions** tab to see CI/CD workflows

---

## What Gets Pushed

✅ Source code (Java files)
✅ Maven configuration (pom.xml)
✅ Documentation (README.md, CICD-SETUP.md)
✅ Git history (3 commits)
✅ .gitignore file

---

## Current Commits Ready to Push

```
3896f2d - ci: Add GitHub Actions CI/CD setup documentation
6044156 - docs: Add comprehensive README with API documentation
199872c - Initial commit: Spring Boot REST API with JWT authentication
```

---

## Troubleshooting

### If you get "remote already exists"
```bash
git remote remove origin
git remote add origin https://github.com/YOUR_USERNAME/rest-demo.git
```

### If you get "permission denied"
- Check your GitHub SSH keys or use HTTPS with personal access token
- Or use: `git config --global user.email "your@email.com"`

### If you get "fatal: not a git repository"
```bash
cd "c:\Users\GANESH\Downloads\rest-demo (2)\rest-demo"
```

---

Done! Push your code now! 🚀
