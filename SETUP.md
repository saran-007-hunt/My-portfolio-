# Portfolio Setup Guide

## Quick Start Guide for GitHub

### Step 1: Create a New Repository on GitHub

1. Go to [GitHub](https://github.com)
2. Click the "+" icon in the top right corner
3. Select "New repository"
4. Name your repository (e.g., `portfolio`)
5. Make it **Public**
6. **DO NOT** initialize with README (we already have one)
7. Click "Create repository"

### Step 2: Upload Files to GitHub

You have two options:

#### Option A: Using GitHub Web Interface (Easiest)

1. On your new repository page, click "uploading an existing file"
2. Drag and drop all files:
   - `index.html`
   - `README.md`
   - `.gitignore`
3. Add a commit message: "Initial commit"
4. Click "Commit changes"

#### Option B: Using Git Command Line

```bash
# Navigate to the portfolio folder
cd saran-portfolio

# Initialize git repository
git init

# Add all files
git add .

# Commit the files
git commit -m "Initial commit"

# Add your GitHub repository as remote
git remote add origin https://github.com/saran-007-hunt/portfolio.git

# Push to GitHub
git branch -M main
git push -u origin main
```

### Step 3: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click on "Settings" tab
3. Scroll down and click on "Pages" in the left sidebar
4. Under "Source", select "main" branch
5. Keep the folder as "/ (root)"
6. Click "Save"
7. Wait a few minutes for deployment

### Step 4: Access Your Live Portfolio

Your portfolio will be available at:
```
https://saran-007-hunt.github.io/portfolio/
```

Or if you named your repository `saran-007-hunt.github.io`:
```
https://saran-007-hunt.github.io/
```

## Updating Your Portfolio

### Using GitHub Web Interface:
1. Navigate to the file you want to edit
2. Click the pencil icon (Edit this file)
3. Make your changes
4. Scroll down and commit changes

### Using Git:
```bash
# Make your changes to the files
# Then:
git add .
git commit -m "Updated portfolio content"
git push
```

Your changes will be live in a few minutes!

## Customization Tips

### Update Personal Information
- Open `index.html`
- Search for email, LinkedIn URL, or other personal details
- Replace with your information

### Add More Projects
- Find the projects section in `index.html`
- Copy an existing project card
- Modify the content with your project details

### Change Colors
- Look for the `:root` section in the CSS
- Modify the color variables to match your brand

## Troubleshooting

**Portfolio not showing?**
- Check that GitHub Pages is enabled in Settings
- Ensure your main file is named `index.html`
- Wait 5-10 minutes after enabling Pages

**Images not loading?**
- Make sure image paths are relative (e.g., `./images/photo.jpg`)
- Verify images are uploaded to the repository

**Custom domain?**
- In GitHub Pages settings, add your custom domain
- Update DNS settings with your domain provider

## Need Help?

Check out:
- [GitHub Pages Documentation](https://docs.github.com/en/pages)
- [Git Basics](https://git-scm.com/book/en/v2/Getting-Started-Git-Basics)

---

Happy coding! 🚀
