# ✦ Dear Angels — Deploy Guide

## What's in this folder

```
dear-angels/
├── public/
│   └── index.html       ← the app
├── api/
│   └── oracle.js        ← serverless function (hides your API key)
├── vercel.json          ← Vercel config
└── README.md
```

## Deploy in 5 minutes (free)

### Step 1 — Create accounts (both free)
- **GitHub**: github.com/signup
- **Vercel**: vercel.com/signup (sign in with GitHub)

### Step 2 — Put the project on GitHub
1. Go to github.com → click **New repository**
2. Name it `dear-angels`, set to **Public**, click **Create**
3. Upload all files (drag and drop works) — keep the folder structure intact
4. Click **Commit changes**

### Step 3 — Deploy on Vercel
1. Go to vercel.com → **Add New Project**
2. Import your `dear-angels` GitHub repo
3. Click **Deploy** (no build settings needed)

### Step 4 — Add your secret API key
1. In Vercel, go to your project → **Settings** → **Environment Variables**
2. Add a new variable:
   - **Name**: `ANTHROPIC_API_KEY`
   - **Value**: your `sk-ant-...` key from console.anthropic.com
3. Click **Save**
4. Go to **Deployments** → click the three dots on your latest deploy → **Redeploy**

### Step 5 — Share it ✦
Your app is now live at `your-project-name.vercel.app`

---

## Cost
- Vercel: **free** for personal projects
- Anthropic API: each reading costs roughly **$0.01–0.02**
- Add a few dollars of credit at console.anthropic.com → Billing

## Custom domain (optional)
In Vercel → Settings → Domains, you can point any domain you own to the app.
