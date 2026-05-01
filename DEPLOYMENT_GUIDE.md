# GitHub Pages Deployment Guide

## Step 1: Create GitHub Repository

1. Go to [GitHub](https://github.com) and log in to your account
2. Click the "+" icon in the top right corner and select "New repository"
3. Repository name: `portfolio-website` (or your preferred name)
4. Description: "Professional portfolio website showcasing my skills and projects"
5. Make it **Public** (required for GitHub Pages free tier)
6. **Do not** initialize with README, .gitignore, or license (we already have files)
7. Click "Create repository"

## Step 2: Connect Local Repository to GitHub

Once the repository is created, GitHub will show you the existing repository commands. Use these commands:

```bash
git remote add origin https://github.com/yourusername/portfolio-website.git
git branch -M main
git push -u origin main
```

Replace `yourusername` with your actual GitHub username.

## Step 3: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click on "Settings" tab
3. Scroll down to "Pages" section in the left sidebar
4. Under "Build and deployment", select:
   - Source: **Deploy from a branch**
   - Branch: **main**
   - Folder: **/(root)**
5. Click "Save"

## Step 4: Wait for Deployment

- GitHub will take 1-2 minutes to build and deploy your site
- You'll see a green checkmark when it's ready
- Your site will be available at: `https://yourusername.github.io/portfolio-website`

## Step 5: Verify Your Website

Visit your public URL to confirm everything is working:
- Navigation should work smoothly
- All sections should be visible
- Contact form should show validation
- Mobile responsiveness should work

## Alternative: Using GitHub Desktop (GUI Method)

If you prefer using GitHub Desktop:

1. Install [GitHub Desktop](https://desktop.github.com/)
2. Click "File" → "Add Local Repository"
3. Select your `R_needed` folder
4. Click "Publish repository" in the top right
5. Fill in repository details and make it public
6. After publishing, go to repository settings and enable Pages as above

## Custom Domain (Optional)

If you want to use a custom domain:

1. In repository Settings → Pages, add your custom domain
2. Add a `CNAME` file to your repository with your domain
3. Configure DNS settings with your domain provider

## Files Included in Your Portfolio

- `index.html` - Main website structure
- `style.css` - Complete styling and responsive design
- `script.js` - Interactive features and animations
- `THISHA_M_INTEGRATED_PROFILE.md` - Your comprehensive profile

## Troubleshooting

**If site doesn't load:**
- Check that repository is public
- Verify Pages is enabled in settings
- Wait a few minutes for deployment

**If styles are missing:**
- Ensure all files are pushed to GitHub
- Check file names (case-sensitive)

**If contact form doesn't work:**
- The form shows validation but doesn't actually send emails
- For real functionality, you'd need a backend service

## Next Steps

Once deployed, you can:
- Share your portfolio link on LinkedIn
- Add it to your resume
- Update content as needed
- Add new projects or achievements

Your portfolio will be live and accessible to anyone worldwide!
