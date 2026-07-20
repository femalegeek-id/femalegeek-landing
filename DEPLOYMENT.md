# Cloudflare Pages Deployment Guide

This guide will walk you through deploying the FemaleGeek landing page to Cloudflare Pages for **FREE**.

## Prerequisites

- A Cloudflare account (free) - [Sign up here](https://dash.cloudflare.com/sign-up)
- GitHub account (or you can use direct upload)

## 🚀 Deployment Steps

### Option 1: GitHub Integration (Recommended - Auto-deploy on push)

#### Step 1: Push to GitHub

If you haven't already, initialize git and push to GitHub:

```bash
# Navigate to the project directory
cd femalegeek-landing

# Initialize git
git init

# Add all files
git add .

# Commit
git commit -m "Initial commit: FemaleGeek landing page"

# Create main branch
git branch -M main

# Add remote (create the repo on GitHub first)
git remote add origin https://github.com/femalegeek-id/femalegeek-landing.git

# Push to GitHub
git push -u origin main
```

#### Step 2: Connect to Cloudflare Pages

1. **Login to Cloudflare**
   - Go to [https://dash.cloudflare.com/](https://dash.cloudflare.com/)
   - Login or create a free account

2. **Navigate to Pages**
   - Click on **Workers & Pages** in the left sidebar
   - Click **Create application**
   - Select the **Pages** tab
   - Click **Connect to Git**

3. **Connect GitHub**
   - Click **Connect GitHub**
   - Authorize Cloudflare Pages to access your GitHub account
   - Select the repository: `femalegeek-landing`

4. **Configure Build Settings**
   ```
   Project name: femalegeek-landing
   Production branch: main
   Framework preset: None
   Build command: (leave empty)
   Build output directory: /
   Root directory: /
   ```

5. **Environment Variables**
   - None needed for this static site

6. **Deploy**
   - Click **Save and Deploy**
   - Wait 1-2 minutes for deployment

7. **Your site is live!** 🎉
   - You'll get a URL like: `https://femalegeek-landing.pages.dev`
   - Every push to main will automatically deploy

### Option 2: Direct Upload (Quick & Easy)

1. **Login to Cloudflare**
   - Go to [https://dash.cloudflare.com/](https://dash.cloudflare.com/)

2. **Create a New Project**
   - Click **Workers & Pages** → **Create application** → **Pages**
   - Click **Upload assets**

3. **Upload Files**
   - Drag and drop the entire `femalegeek-landing` folder
   - OR click to browse and select all files:
     - index.html
     - styles.css
     - script.js
     - _headers
     - _redirects

4. **Name Your Project**
   - Project name: `femalegeek-landing`
   - Click **Deploy site**

5. **Done!**
   - Your site will be live at: `https://femalegeek-landing.pages.dev`

### Option 3: Wrangler CLI (For Developers)

```bash
# Install Wrangler globally
npm install -g wrangler

# Login to Cloudflare
wrangler login

# Create a new Pages project
wrangler pages project create femalegeek-landing

# Deploy
wrangler pages publish . --project-name=femalegeek-landing

# Your site is live!
```

## 🌐 Custom Domain Setup

### Prerequisites
- You own a domain (e.g., `femalegeek.id`)
- Domain nameservers are pointed to Cloudflare (or you can use CNAME)

### Steps

#### Option A: Domain on Cloudflare (Easiest)

1. **Add Domain to Cloudflare**
   - Go to Cloudflare Dashboard
   - Click **Add a site**
   - Enter your domain
   - Follow the nameserver setup instructions

2. **Add Custom Domain to Pages**
   - Go to your Pages project
   - Click **Custom domains** tab
   - Click **Set up a custom domain**
   - Enter your domain: `femalegeek.id` or `www.femalegeek.id`
   - Cloudflare will automatically configure DNS
   - SSL certificate is automatically provisioned

3. **Wait for Propagation**
   - Usually takes 5-15 minutes
   - Check status in the Custom domains tab

#### Option B: External DNS (Using CNAME)

If your domain is not on Cloudflare:

1. **Add Custom Domain**
   - In Pages project → **Custom domains** → **Set up a custom domain**
   - Enter: `www.femalegeek.id`

2. **Add CNAME Record**
   - Go to your DNS provider
   - Add a CNAME record:
     ```
     Type: CNAME
     Name: www
     Value: femalegeek-landing.pages.dev
     TTL: Auto or 3600
     ```

3. **SSL Setup**
   - Cloudflare will automatically provision SSL
   - May take 24-48 hours for full propagation

### Domain Examples

| Configuration | Record Type | Name | Value |
|--------------|-------------|------|-------|
| Apex domain | CNAME/ALIAS | @ | femalegeek-landing.pages.dev |
| Subdomain | CNAME | www | femalegeek-landing.pages.dev |
| Subdomain | CNAME | landing | femalegeek-landing.pages.dev |

## 🔄 Continuous Deployment

With GitHub integration, every time you push to your repository:

```bash
# Make changes to your files
git add .
git commit -m "Update hero section"
git push

# Cloudflare Pages automatically deploys! ✨
```

## 📊 Monitoring & Analytics

### Enable Web Analytics (Free)

1. Go to your Pages project
2. Click **Analytics** tab
3. Click **Enable Web Analytics**
4. Copy the provided script tag
5. Add it to your `index.html` before `</body>`:

```html
<!-- Cloudflare Web Analytics -->
<script defer src='https://static.cloudflareinsights.com/beacon.min.js' 
        data-cf-beacon='{"token": "YOUR_TOKEN_HERE"}'></script>
```

### What You Get
- Page views
- Unique visitors
- Top pages
- Referrers
- Countries
- Devices & browsers

## 🔒 Security Features (Included Free)

- ✅ Automatic HTTPS/SSL
- ✅ DDoS protection
- ✅ Web Application Firewall (WAF)
- ✅ Bot protection
- ✅ Always Online™
- ✅ HTTP/2 and HTTP/3 support

## 🚀 Performance Optimizations

Cloudflare Pages automatically provides:
- **Global CDN**: Site served from 300+ data centers worldwide
- **Automatic caching**: Static assets cached at the edge
- **Brotli compression**: Smaller file sizes
- **HTTP/3 & QUIC**: Faster connections
- **Image optimization**: Coming soon

## 🐛 Troubleshooting

### Build Failed
- Check that files are in the root directory
- Make sure there's no build command set

### 404 Error
- Ensure `index.html` is in the root
- Check file names are exactly: `index.html`, `styles.css`, `script.js`

### CSS/JS Not Loading
- Check file paths in `index.html`
- Ensure files are uploaded/committed

### Custom Domain Not Working
- Wait 24-48 hours for DNS propagation
- Check CNAME record is correct
- Try clearing browser cache

## 📈 Next Steps

After deployment, consider:

1. **Enable Web Analytics** for visitor insights
2. **Set up custom domain** for professional URL
3. **Add a robots.txt** for SEO
4. **Create a sitemap.xml** for search engines
5. **Set up redirects** if migrating from old site

## 💰 Pricing

Cloudflare Pages is **FREE** for:
- ✅ Unlimited sites
- ✅ Unlimited requests
- ✅ Unlimited bandwidth
- ✅ 500 builds per month
- ✅ 1 build at a time
- ✅ Built-in SSL certificates
- ✅ Global CDN

**Paid plans** ($20/month) offer:
- 5,000 builds/month
- 5 concurrent builds
- Advanced features

For a landing page like this, the **free plan is perfect**!

## 📞 Support

Need help?
- [Cloudflare Pages Docs](https://developers.cloudflare.com/pages/)
- [Cloudflare Community](https://community.cloudflare.com/)
- [FemaleGeek Community](https://t.me/femalegeek)

---

Happy Deploying! 🚀
