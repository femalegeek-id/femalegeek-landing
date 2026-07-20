# 🔐 Deploy to Specific Cloudflare Account

## Current Status
✅ Code is on GitHub: https://github.com/femalegeek-id/femalegeek-landing

## Method 1: Via Dashboard (Any Account)

### Step 1: Login to Desired Account
Open: https://dash.cloudflare.com/login

**Important**: Make sure you're logged into the correct Cloudflare account!

### Step 2: Deploy
1. Click: **Workers & Pages**
2. Click: **Create application** → **Pages** → **Connect to Git**
3. Authorize GitHub (if not done)
4. Select: **femalegeek-id/femalegeek-landing**
5. Configure:
   - Project name: `femalegeek-landing`
   - Production branch: `main`
   - Framework: None
   - Build command: (empty)
   - Build output: `/`
6. Click: **Save and Deploy**

✅ Site will be under THIS account!

---

## Method 2: Via Wrangler CLI (Specific Account)

### Prerequisites
Update Node.js to v22+ first:
```bash
# Using nvm (recommended)
nvm install 22
nvm use 22

# Or download from: https://nodejs.org/
```

### Step 1: Install/Update Wrangler
```bash
npm install -g wrangler@latest
```

### Step 2: Login to Specific Account
```bash
# This will open browser to login
wrangler login
```
**Important**: Login with the account you want to use!

### Step 3: Deploy
```bash
cd /Users/anneregina/femalegeek/femalegeek-landing

# Create project
wrangler pages project create femalegeek-landing

# Deploy
wrangler pages publish . --project-name=femalegeek-landing
```

### Step 4: Verify
```bash
# Check which account you're using
wrangler whoami

# List your projects
wrangler pages project list
```

---

## Method 3: Manual Wrangler Account Switch

If you have multiple Cloudflare accounts:

```bash
# Logout current account
wrangler logout

# Login to different account
wrangler login
# (Browser will open - login with desired account)

# Verify
wrangler whoami

# Deploy
wrangler pages publish . --project-name=femalegeek-landing
```

---

## 🔍 Which Account Is Currently Active?

### Via Wrangler
```bash
wrangler whoami
```

### Via Dashboard
Just check which account you're logged into:
https://dash.cloudflare.com/

---

## 🌐 Custom Domain Setup

After deployment, add your domain (works on any account):

1. Go to: Your Cloudflare Pages project
2. Click: **Custom domains**
3. Add: `femalegeek.id`

**Note**: The domain must be added to the same Cloudflare account OR use CNAME from external DNS.

---

## 📊 Team Access (Optional)

If deploying to org account, add team members:

1. Cloudflare Dashboard → **Account** → **Members**
2. Click: **Invite member**
3. Enter email + set role
4. They can manage the Pages project

---

## 🔐 Best Practice

**For femalegeek community site:**
- ✅ Use shared/org account (if available)
- ✅ Add team members for collaboration
- ✅ Use custom domain: femalegeek.id

**For personal testing:**
- ✅ Use personal account
- ✅ Test first before moving to org

---

## ❓ Need Help?

Which account do you want to use?
1. Personal account
2. Organization account
3. New account (need to create)

Let me know and I'll guide you through the specific steps!

