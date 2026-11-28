# JET DATES shop

A small multilingual product shop for JET DATES, with English, French, and Arabic interfaces. The storefront includes product detail views, a cart, delivery details, and a photo gallery for رغوة التمر.

## Files

- `index.html` — the storefront, styles, product data, and interactions
- `pics/` — product photos referenced by relative paths in the page

## Create the public GitHub repository

Create a new public repository named `jet-dates-shop` on GitHub. Leave “Add a README” unchecked because this project already has one. Then, in PowerShell, run these commands from the project folder (replace `YOUR_GITHUB_USERNAME` with your GitHub username):

```powershell
cd D:\PPProject
git init
git add index.html README.md pics
git commit -m "Add JET DATES shop website"
git branch -M main
git remote add origin https://github.com/YOUR_GITHUB_USERNAME/jet-dates-shop.git
git push -u origin main
```

GitHub may ask you to sign in in a browser during the push. The repository will contain the website source and photos. It will not automatically publish the website; GitHub Pages can be enabled separately in the repository settings if you want a public website URL.

## Current checkout status

Checkout currently uses the existing manual Instagram flow. Email delivery to `nanoamrane@gmail.com` has not been connected; it needs a backend or hosted form service before orders can be delivered automatically by email.
