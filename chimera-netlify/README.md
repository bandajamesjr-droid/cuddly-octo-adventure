# Chimera Credit Solutions — Website

## Deploy to Netlify (Drag & Drop — No coding needed)

### Step 1 — Install Node.js
Download and install from: https://nodejs.org (choose the LTS version)

### Step 2 — Open a terminal in this folder
- **Windows**: Right-click the folder → "Open in Terminal"
- **Mac**: Right-click the folder → "New Terminal at Folder"

### Step 3 — Install dependencies
```
npm install
```
*(This takes 2–3 minutes the first time)*

### Step 4 — Build the website
```
npm run build
```
*(Creates a `build/` folder — this is your finished website)*

### Step 5 — Deploy to Netlify
1. Go to https://netlify.com and sign up for a free account
2. From your dashboard click **"Add new site"** → **"Deploy manually"**
3. Drag and drop the **`build`** folder onto the Netlify page
4. Your site is live in seconds! Netlify gives you a URL like `https://random-name-123.netlify.app`

---

## Connect your custom domain (www.chimera.co.zm)

1. In Netlify dashboard → **Domain settings** → **Add custom domain**
2. Type: `www.chimera.co.zm` and click Verify
3. Log into your domain registrar (where you bought chimera.co.zm)
4. Add a **CNAME record**:
   - Name: `www`
   - Value: your Netlify URL (e.g. `random-name-123.netlify.app`)
5. Wait up to 24 hours for DNS to update
6. Netlify automatically adds free HTTPS/SSL

---

## Test locally (optional)
```
npm start
```
Opens the website at http://localhost:3000
