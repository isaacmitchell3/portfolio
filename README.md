# Portfolio Site — Setup Notes

## Folder structure
- `index.html` — home page, links to all case studies
- `case-studies/*.html` — one page per case study (fill in the [TODO] sections)
- `css/style.css` — shared styling for every page
- `assets/` — images, PDFs, and the resume; referenced by the HTML pages
- `CNAME` — tells GitHub Pages to serve the site at isaacgmitchell.com (see below)

## To preview locally
Just double-click `index.html` — no server needed, it opens straight in your browser.

## Publishing with GitHub Pages

1. **Create a GitHub account** at github.com if you don't have one.
2. **Install Git** if it's not already on your Mac — open Terminal and type `git --version`; if it's missing, it'll prompt you to install the Xcode command line tools.
3. **Create a new repository** on github.com. Name it whatever you want (e.g. `portfolio`), keep it Public, don't add a README/gitignore (you already have files).
4. From Terminal, `cd` into this `Portfolio Site` folder, then run:
   ```
   git init
   git add .
   git commit -m "Initial portfolio site"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/portfolio.git
   git push -u origin main
   ```
5. On GitHub, go to the repo's **Settings → Pages**. Under "Build and deployment," set Source to **Deploy from a branch**, branch **main**, folder **/ (root)**. Save.
6. GitHub gives you a live URL, usually `https://YOUR-USERNAME.github.io/portfolio/` — it takes a minute or two to go live after the first push.
7. Any time you edit a file, just repeat: `git add .`, `git commit -m "update"`, `git push` — the live site updates automatically within a minute.

## Connecting isaacgmitchell.com

A `CNAME` file is already sitting in this folder with `isaacgmitchell.com` in it, so once you push to GitHub it'll show up automatically in Settings → Pages as the custom domain (double check it did — you'll see it in the "Custom domain" field there).

The other half happens at whoever you bought the domain through (Namecheap, GoDaddy, Squarespace Domains, etc.) — log in there and find DNS settings for isaacgmitchell.com, then add these records:

**For the root domain (isaacgmitchell.com):**
Add four `A` records, all with host `@`, pointing to:
```
185.199.108.153
185.199.109.153
185.199.110.153
185.199.111.153
```

**For www (optional, if you also want www.isaacgmitchell.com to work):**
Add one `CNAME` record, host `www`, pointing to:
```
YOUR-USERNAME.github.io
```

Once both sides are set (the CNAME file pushed to GitHub, and the DNS records added at your registrar), go back to Settings → Pages on GitHub and check "Enforce HTTPS" once it's available — it may be greyed out for the first several minutes to a few hours while GitHub provisions the certificate and DNS propagates. If it's still not working after 24 hours, the most common issue is a typo in the DNS records or a leftover conflicting record (like a default parking-page A record) at the registrar.

## Still to do
- Fill in the [TODO] sections in the three unfinished case study pages (financial model, DriveUp, MTB Crew) — the locker system page is fully written as a template to match.
- Drop real photos/screenshots into `assets/` and update the `<img class="hero">` src paths.
- Export the financial model, lean canvas, and hours log as PDFs into `assets/` so the "View (PDF)" links work.
