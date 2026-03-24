# Klutch Entertainment – Website

Professional acrobatic entertainment website for Steve "Klutch" Kluchin, based in Austin, TX.

## Live Site

Once deployed: `https://klutchentertainment.com` (or your Cloudflare Pages URL)

## Tech Stack

- **Pure HTML/CSS/JS** — no build step, no dependencies
- **Google Fonts** — Playfair Display + Outfit
- **Cloudinary** (optional) — for image/video hosting

## Deploy to Cloudflare Pages (Free)

1. Push this repo to GitHub
2. Go to [Cloudflare Pages](https://pages.cloudflare.com)
3. Click **Create a project** → **Connect to Git**
4. Select this repository
5. Configure:
   - **Build command:** (leave empty)
   - **Build output directory:** `/`
6. Click **Save and Deploy**
7. (Optional) Add a custom domain in Cloudflare Pages settings

## Adding Photos & Videos (Cloudinary)

1. Create a free [Cloudinary](https://cloudinary.com) account
2. Note your **Cloud Name** from the dashboard
3. Upload photos into organized folders:
   - `klutch/hero` — hero background
   - `klutch/about` — headshot/portrait
   - `klutch/gallery` — performance photos
   - `klutch/videos` — performance videos
4. In `index.html`, replace gallery placeholder items with:
   ```html
   <img src="https://res.cloudinary.com/YOUR_CLOUD_NAME/image/upload/w_600,q_auto,f_auto/klutch/gallery/your-image.jpg" alt="Description">
   ```

## Connecting a Form Backend

The booking form currently shows a success message client-side. To receive real submissions:

### Option A: Formspree (Free tier: 50 submissions/month)
1. Sign up at [formspree.io](https://formspree.io)
2. Create a new form, get your form ID
3. Change `<form class="form" onsubmit="submitForm(event)">` to:
   ```html
   <form class="form" action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
   ```
4. Add `name` attributes to all form inputs

### Option B: Netlify Forms (if using Netlify instead)
Add `netlify` attribute to the form tag.

## Custom Domain

1. In Cloudflare Pages → your project → Custom domains
2. Add `klutchentertainment.com`
3. Update your domain's nameservers to Cloudflare (if not already)
4. SSL is automatic and free

## File Structure

```
klutch-entertainment-site/
├── index.html          # Complete single-page website
├── README.md           # This file
├── images/             # Local images (optional, for GitHub-hosted media)
│   └── .gitkeep
└── CNAME               # Custom domain (optional)
```

## Editing Content

All content is in `index.html`. Key sections:
- **Hero** — search for `class="hero"`
- **Services** — search for `class="svc"`
- **Gallery** — search for `galleryData` in the `<script>` tag
- **About** — search for `class="about-grid"`
- **Contact** — search for `class="contact-grid"`

## License

© 2026 Klutch Entertainment. All rights reserved.
