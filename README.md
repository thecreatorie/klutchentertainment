# Klutch Entertainment Website

## IMPORTANT: Deploy Instructions

You must push the ENTIRE folder contents to GitHub, not just index.html.

### Quick Deploy:

```bash
cd klutch-entertainment-site
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/YOUR_USERNAME/klutch-entertainment-site.git
git branch -M main
git push -u origin main
```

Then go to Cloudflare Pages → Create Project → Connect to Git → Select this repo → Build output: `/` → Deploy.

### File Structure (ALL files must be pushed):
```
klutch-entertainment-site/
├── index.html          ← The website
├── img/                ← Stock photos (MUST be included)
│   ├── aerial-silks-split.jpg
│   ├── coaching-studio.jpg
│   ├── event-crowd.jpg
│   ├── flexibility-purple.jpg
│   ├── acro-sunset-beach.jpg
│   ├── acro-couple-purple.jpg
│   ├── pose-blue-smoke.jpg
│   └── pose-blue-floor.jpg
├── CNAME
├── .gitignore
└── README.md
```
