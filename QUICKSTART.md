# 🚀 Quick Start Guide

Get your FemaleGeek landing page live in **5 minutes**!

## ✅ What You Have

A complete, production-ready landing page with:
- ✨ Modern, responsive design
- 📱 Mobile-friendly
- ⚡ Fast loading (pure HTML/CSS/JS)
- 🔒 Security headers included
- 🎨 Purple/pink gradient theme
- 📊 Analytics-ready

## 🎯 Deploy Now (Choose One Method)

### Method 1: GitHub + Cloudflare (Best for ongoing updates)

```bash
# 1. Create a new repository on GitHub named: femalegeek-landing

# 2. Push this code
git remote add origin https://github.com/femalegeek-id/femalegeek-landing.git
git push -u origin main

# 3. Deploy on Cloudflare:
# - Go to: https://dash.cloudflare.com/
# - Click: Workers & Pages → Create application → Pages
# - Click: Connect to Git → Select your repo
# - Click: Save and Deploy
# 
# ✅ Done! Your site is live at: femalegeek-landing.pages.dev
```

### Method 2: Direct Upload (Fastest)

```bash
# 1. Create a zip
zip -r femalegeek-landing.zip . -x "*.git*" -x "*.DS_Store"

# 2. Upload to Cloudflare:
# - Go to: https://dash.cloudflare.com/
# - Click: Workers & Pages → Create application → Pages
# - Click: Upload assets
# - Drag and drop the zip file
#
# ✅ Done! Your site is live instantly!
```

### Method 3: Wrangler CLI

```bash
# Install and deploy
npm install -g wrangler
wrangler login
wrangler pages project create femalegeek-landing
wrangler pages publish . --project-name=femalegeek-landing
```

## 🌐 Add Custom Domain (Optional)

1. Go to your Pages project in Cloudflare
2. Click **Custom domains** tab
3. Click **Set up a custom domain**
4. Enter: `femalegeek.id`
5. Follow DNS instructions
6. Wait 5-15 minutes

✅ Done! Your site is at: `https://femalegeek.id`

## 🎨 Customize Content

### Update Text
Edit `index.html`:
- **Line 64-66**: Hero title and subtitle
- **Line 50-54**: Navigation menu items
- **Line 70-77**: Statistics (members, events, workshops)

### Change Colors
Edit `styles.css` (lines 1-9):
```css
:root {
    --primary: #8b5cf6;      /* Change this */
    --secondary: #ec4899;     /* And this */
}
```

### Add Social Links
Edit `index.html`:
- **Line 262**: Telegram link
- **Line 263**: GitHub link
- **Line 468-478**: Footer social links

## 📊 Enable Analytics

Add before `</body>` in `index.html`:
```html
<!-- Cloudflare Web Analytics -->
<script defer src='https://static.cloudflareinsights.com/beacon.min.js' 
        data-cf-beacon='{"token": "YOUR_TOKEN"}'></script>
```

Get your token:
1. Cloudflare Dashboard → Web Analytics
2. Add a site
3. Copy the token

## 🧪 Test Locally

```bash
# Python
python -m http.server 8000

# Node.js
npx http-server

# PHP
php -S localhost:8000
```

Visit: `http://localhost:8000`

## 📁 Project Files

```
femalegeek-landing/
├── index.html          # Main page (edit content here)
├── styles.css          # All styles (edit colors/design here)
├── script.js           # Interactions (mobile menu, animations)
├── _headers            # Security headers (leave as-is)
├── _redirects          # URL redirects (optional)
├── robots.txt          # SEO (update domain)
├── sitemap.xml         # SEO (update domain)
├── README.md           # Full documentation
├── DEPLOYMENT.md       # Detailed deployment guide
└── QUICKSTART.md       # This file!
```

## 🎯 Next Steps

1. ✅ Deploy to Cloudflare Pages
2. 🌐 Add custom domain
3. 📊 Enable Web Analytics
4. 📧 Update contact information
5. 🎨 Customize colors and content
6. 📱 Share with the community!

## 💡 Tips

- **Free hosting**: Cloudflare Pages is 100% free
- **Auto-deploy**: Connect GitHub for automatic deployments
- **Fast & secure**: Global CDN + free SSL included
- **No coding needed**: Just edit text in HTML files

## ❓ Need Help?

- 📖 Full docs: See `README.md`
- 🚀 Deployment guide: See `DEPLOYMENT.md`
- 💬 Community: https://t.me/femalegeek
- 📧 Email: hello@femalegeek.id

---

**Ready to launch?** Pick a deployment method above and go live! 🎉
