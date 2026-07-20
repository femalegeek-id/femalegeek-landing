# FemaleGeek Landing Page

A modern, responsive landing page for the FemaleGeek community - empowering women in technology.

## 🌟 Features

- **Modern Design**: Clean, professional design with gradient accents
- **Fully Responsive**: Works perfectly on desktop, tablet, and mobile devices
- **Fast Loading**: Pure HTML, CSS, and vanilla JavaScript - no frameworks
- **Smooth Animations**: Scroll animations and interactive elements
- **SEO Optimized**: Semantic HTML and meta tags for better search visibility

## 🚀 Quick Start

### Local Development

Simply open `index.html` in your web browser, or use a local server:

```bash
# Using Python 3
python -m http.server 8000

# Using Node.js (http-server)
npx http-server

# Using PHP
php -S localhost:8000
```

Then visit `http://localhost:8000` in your browser.

## 📦 Deployment to Cloudflare Pages

### Method 1: GitHub Integration (Recommended)

1. **Push to GitHub**:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/femalegeek-id/femalegeek-landing.git
   git push -u origin main
   ```

2. **Deploy to Cloudflare Pages**:
   - Go to [Cloudflare Dashboard](https://dash.cloudflare.com/)
   - Navigate to **Pages** → **Create a project**
   - Click **Connect to Git**
   - Select your GitHub repository
   - Configure build settings:
     - **Framework preset**: None
     - **Build command**: (leave empty)
     - **Build output directory**: `/`
   - Click **Save and Deploy**

3. **Your site will be live at**: `https://femalegeek-landing.pages.dev`
   - You can add a custom domain in the Cloudflare Pages settings

### Method 2: Direct Upload

1. **Create a zip file** of the project
2. Go to [Cloudflare Dashboard](https://dash.cloudflare.com/)
3. Navigate to **Pages** → **Create a project** → **Upload assets**
4. Upload your zip file or drag the folder
5. Your site will be deployed instantly

### Method 3: Wrangler CLI

```bash
# Install Wrangler
npm install -g wrangler

# Login to Cloudflare
wrangler login

# Deploy
wrangler pages project create femalegeek-landing
wrangler pages publish . --project-name=femalegeek-landing
```

## 📁 Project Structure

```
femalegeek-landing/
├── index.html          # Main HTML file
├── styles.css          # All styles
├── script.js           # JavaScript functionality
├── README.md           # Documentation
└── .gitignore         # Git ignore rules
```

## 🎨 Customization

### Colors

Edit CSS variables in `styles.css`:

```css
:root {
    --primary: #8b5cf6;      /* Primary purple */
    --primary-dark: #7c3aed;  /* Darker purple */
    --secondary: #ec4899;     /* Pink accent */
    --dark: #1e1b4b;         /* Dark text */
    /* ... */
}
```

### Content

Edit text and links directly in `index.html`:
- Hero section: Update title, subtitle, and stats
- About section: Modify mission, vision, values
- Events section: Add/remove event cards
- Contact information: Update email and social links

### Images

To add images:
1. Create an `images` folder
2. Add your images
3. Update image paths in HTML:
   ```html
   <img src="images/your-image.jpg" alt="Description">
   ```

## 🔧 Features Breakdown

### Sections
- **Hero**: Eye-catching header with CTA and community stats
- **About**: Mission, vision, and values
- **Community**: Community features and benefits
- **Events**: Upcoming events and workshops
- **Resources**: Learning materials and tools
- **Join CTA**: Call-to-action with community links
- **Contact**: Contact information
- **Footer**: Links and social media

### Interactive Features
- Smooth scrolling navigation
- Mobile-responsive hamburger menu
- Scroll animations
- Animated statistics counter
- Hover effects on cards

## 🌐 Custom Domain Setup

After deploying to Cloudflare Pages:

1. Go to your Pages project settings
2. Click on **Custom domains**
3. Click **Set up a custom domain**
4. Enter your domain (e.g., `femalegeek.id`)
5. Follow the DNS configuration instructions
6. Wait for DNS propagation (usually a few minutes)

## 📝 License

MIT License - Feel free to use this for your community!

## 🤝 Contributing

Contributions are welcome! Feel free to submit issues and pull requests.

## 📞 Support

For questions or support, reach out to:
- Email: hello@femalegeek.id
- Telegram: @femalegeek
- GitHub: [@femalegeek-id](https://github.com/femalegeek-id)

---

Built with 💜 by the FemaleGeek community
