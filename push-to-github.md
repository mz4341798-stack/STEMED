# Push stemed Website to GitHub

Your files are committed locally. Follow these steps to push to GitHub:

## Option 1: Create Repository on GitHub Website

1. Go to https://github.com/new
2. Create a new repository named `stemed` (or any name you prefer)
3. **DO NOT** initialize with README, .gitignore, or license
4. Copy the repository URL (e.g., `https://github.com/YOUR_USERNAME/stemed.git`)

Then run these commands (replace YOUR_USERNAME with your GitHub username):

```powershell
cd C:\Users\michz\Downloads
git remote add origin https://github.com/YOUR_USERNAME/stemed.git
git branch -M main
git push -u origin main
```

## Option 2: Use GitHub CLI (if installed)

```powershell
cd C:\Users\michz\Downloads
gh repo create stemed --public --source=. --remote=origin --push
```

## After Pushing

Your website will be available on GitHub. You can also:
- Enable GitHub Pages to host it for free
- Share the repository with others
- Continue making updates and pushing changes

## Update Git Config (Recommended)

To set your GitHub identity for future commits:

```powershell
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```
