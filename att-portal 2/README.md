# AT&T Order Portal — Vercel Deployment Guide

## What's in this project

```
att-portal/
├── api/
│   └── chat.js          ← Secure serverless function (hides your API key)
├── public/
│   └── index.html
├── src/
│   ├── index.js
│   └── App.jsx          ← Your full portal
├── package.json
├── vercel.json
└── README.md
```

---

## Step-by-Step Deploy (takes ~5 minutes)

### 1. Get a free Vercel account
Go to https://vercel.com and sign up (use GitHub for easiest setup).

### 2. Get your Anthropic API Key
Go to https://console.anthropic.com → API Keys → Create Key.
Copy it — you'll need it in Step 5.

### 3. Upload this project to GitHub
- Go to https://github.com and create a new repository (call it `att-portal`)
- Upload all these files into it (drag and drop works)

### 4. Connect to Vercel
- In Vercel dashboard, click "Add New Project"
- Import your GitHub repo `att-portal`
- Framework Preset: **Create React App**
- Click Deploy

### 5. Add your API Key (IMPORTANT)
- In your Vercel project, go to **Settings → Environment Variables**
- Add a new variable:
  - **Name:** `ANTHROPIC_API_KEY`
  - **Value:** (paste your key from Step 2)
- Click Save, then go to **Deployments** and click **Redeploy**

### 6. You're live!
Vercel gives you a URL like: `https://att-portal-yourname.vercel.app`

Share that link with your customers — the AI chat will work, your API key stays hidden.

---

## Updating the portal later
Just edit `src/App.jsx` in GitHub and push — Vercel auto-deploys in ~1 minute.

## Custom domain (optional)
In Vercel → Settings → Domains, you can add your own domain like `orders.yourname.com`.

---

## Questions?
The AI assistant uses the `claude-sonnet-4-20250514` model.
Anthropic API pricing: ~$0.003 per conversation — very low cost.
