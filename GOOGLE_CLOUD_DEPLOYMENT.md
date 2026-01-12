# Google Cloud Deployment Options for CGS Website

This static website can be hosted on Google Cloud using several methods. Here are the best options:

## Option 1: Firebase Hosting (Recommended - Easiest)

Firebase Hosting is Google's hosting service specifically designed for static sites. It has a generous free tier and is very easy to set up.

### Setup Steps:

1. **Install Firebase CLI:**
   ```bash
   npm install -g firebase-tools
   ```

2. **Login to Firebase:**
   ```bash
   firebase login
   ```

3. **Initialize Firebase in your project:**
   ```bash
   firebase init hosting
   ```
   - Select "Use an existing project" or create a new one
   - Public directory: `.` (current directory)
   - Single-page app: No
   - GitHub Actions: No (unless you want CI/CD)

4. **Deploy:**
   ```bash
   firebase deploy --only hosting
   ```

5. **Your site will be live at:**
   `https://YOUR_PROJECT_ID.web.app` or `https://YOUR_PROJECT_ID.firebaseapp.com`

### Pros:
- ✅ Free tier (10 GB storage, 360 MB/day transfer)
- ✅ Free HTTPS
- ✅ Fast global CDN
- ✅ Easy custom domain setup
- ✅ Simple deployment process
- ✅ Similar to GitHub Pages

### Free Tier Limits:
- 10 GB storage
- 360 MB/day transfer
- More than enough for most small sites

---

## Option 2: Google Cloud Storage (GCS) Static Website Hosting

GCS can serve static websites directly from a bucket.

### Setup Steps:

1. **Install Google Cloud SDK:**
   Download from: https://cloud.google.com/sdk/docs/install

2. **Authenticate:**
   ```bash
   gcloud auth login
   ```

3. **Create a bucket:**
   ```bash
   gcloud storage buckets create gs://cgs-website-bucket --location=us-central1
   ```

4. **Configure bucket for website hosting:**
   ```bash
   gcloud storage buckets update gs://cgs-website-bucket --web-main-page-suffix=index.html
   ```

5. **Upload files:**
   ```bash
   gcloud storage cp -r . gs://cgs-website-bucket --exclude=".git/**"
   ```

6. **Make files publicly readable:**
   ```bash
   gcloud storage buckets add-iam-policy-binding gs://cgs-website-bucket --member=allUsers --role=roles/storage.objectViewer
   ```

### Pros:
- ✅ Low cost (pay for what you use)
- ✅ Simple once set up
- ✅ Good for simple static sites

### Cons:
- ⚠️ No free tier (but very cheap - ~$0.01/GB/month)
- ⚠️ More setup steps than Firebase
- ⚠️ Less features than Firebase Hosting

---

## Option 3: Google App Engine (Not Recommended for Static Sites)

App Engine can host static sites but is more complex than needed.

### Why Not Recommended:
- More complex setup
- Requires app.yaml configuration
- Designed for applications, not just static sites
- Overkill for this project

---

## Recommendation: Firebase Hosting

For a static website like this, **Firebase Hosting is the best choice** because:
1. **Free tier** - Perfect for small sites
2. **Easy setup** - Simple CLI commands
3. **Fast deployment** - Just one command
4. **Great features** - HTTPS, CDN, custom domains included
5. **Similar to GitHub Pages** - Easy migration path

## Next Steps

If you want to proceed with Firebase Hosting, I can:
1. Check if Firebase CLI is installed
2. Help you set it up
3. Guide you through initialization and deployment

Would you like to proceed with Firebase Hosting?
