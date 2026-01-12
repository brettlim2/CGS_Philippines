# Deployment Guide for CGS Website

This is a static website that can be deployed to various free hosting platforms. Here are the easiest options:

## Option 1: Netlify (Easiest - Drag & Drop)

**Steps:**
1. Go to [https://app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag your entire project folder (the "CGS Website" folder) into the browser window
3. Your site will be live in seconds with a URL like `https://random-name-12345.netlify.app`
4. You can customize the site name in Netlify settings

**Pros:** 
- No account required for basic deployment
- Instant deployment
- Free HTTPS
- Custom domain support

## Option 2: GitHub Pages (Best for Version Control)

**Steps:**
1. Create a GitHub account at [github.com](https://github.com) if you don't have one
2. Create a new repository (e.g., "cgs-website")
3. Initialize git in your project folder:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/cgs-website.git
   git push -u origin main
   ```
4. Go to your repository on GitHub
5. Click **Settings** → **Pages**
6. Under "Source", select **main branch** and `/ (root)` folder
7. Click **Save**
8. Your site will be available at `https://YOUR_USERNAME.github.io/cgs-website/`

**Pros:**
- Free
- Version control built-in
- Easy updates (just push changes)
- Free HTTPS

## Option 3: Vercel (Alternative to Netlify)

**Steps:**
1. Go to [vercel.com](https://vercel.com) and sign up
2. Click "Add New Project"
3. Import your Git repository OR drag and drop your folder
4. Click "Deploy"
5. Your site will be live at `https://your-project.vercel.app`

**Pros:**
- Very fast deployment
- Free HTTPS
- Custom domain support
- Good for static sites

## Option 4: Cloudflare Pages

**Steps:**
1. Go to [pages.cloudflare.com](https://pages.cloudflare.com)
2. Sign up or log in
3. Click "Create a project"
4. Upload your project folder
5. Deploy

**Pros:**
- Free
- Fast global CDN
- Free HTTPS
- Good performance

## Recommended: Netlify (Easiest) or GitHub Pages (Best long-term)

For a quick deployment, use **Netlify drag-and-drop**.
For long-term maintenance with version control, use **GitHub Pages**.

## Notes

- All these services provide free HTTPS (secure connections)
- You can add a custom domain later if needed
- No server configuration needed - just upload your files
- The website will automatically work on all these platforms since it's static HTML/CSS/JS
