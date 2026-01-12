# GitHub Authentication Setup

To push to GitHub, you need to authenticate. GitHub requires a Personal Access Token (PAT) instead of a password.

## Option 1: Create a Personal Access Token (Recommended)

1. Go to GitHub Settings → Developer settings → Personal access tokens → Tokens (classic)
   - Direct link: https://github.com/settings/tokens

2. Click "Generate new token" → "Generate new token (classic)"

3. Give it a name like "CGS Website Deployment"

4. Select expiration (e.g., 90 days or No expiration)

5. Select scopes - at minimum check:
   - ✅ `repo` (Full control of private repositories)

6. Click "Generate token"

7. **COPY THE TOKEN** (you won't see it again!)

8. When you push, use:
   - Username: `brettlim2`
   - Password: **Paste your token here** (not your GitHub password)

## Option 2: Use GitHub CLI (gh)

If you have GitHub CLI installed:
```bash
gh auth login
```

Then push normally:
```bash
git push -u origin main
```

## Option 3: Switch to SSH (Alternative)

If you prefer SSH, you can:
1. Generate an SSH key (if you don't have one)
2. Add it to GitHub
3. Change the remote URL to SSH

Let me know which option you'd like to use!
