# 🏥 DESH SEO Dashboard — Live Data Edition
### Dr. Solanki Eye Hospital · Next.js + Vercel + GA4 + Search Console

Pulls **real-time data** from Google Analytics 4 and Google Search Console. Falls back to demo data when APIs are not connected.

---

## ✅ What This Integrates

| Service | What it shows |
|---|---|
| **Google Analytics 4** | Users, sessions, organic traffic, 14-day trend |
| **Google Search Console** | Clicks, impressions, position, top keywords live |
| **Vercel** | Hosting, auto-deploy, encrypted env var storage |

---

## 🚀 PART 1 — Deploy to Vercel (5 min)

1. Push this folder to GitHub (drag & drop files into a new repo)
2. Go to [vercel.com](https://vercel.com) → Import → Deploy
3. Dashboard works immediately with **demo data** ✅

---

## 🔌 PART 2 — Connect Live Google Data (15 min, one-time)

### Step 1 — Google Cloud Project
1. [console.cloud.google.com](https://console.cloud.google.com) → New Project → name it `desh-seo`
2. **APIs & Services → Library** → Enable **"Google Analytics Data API"**
3. Enable **"Google Search Console API"** too

### Step 2 — Service Account (the "robot" that reads your data)
1. **IAM & Admin → Service Accounts → + Create Service Account**
2. Name: `desh-reader` → Create
3. Click the account → **Keys tab → Add Key → JSON** → downloads to your computer

### Step 3 — Grant GA4 Access
1. [analytics.google.com](https://analytics.google.com) → Admin → Property Access Management → **+ Add**
2. Paste the `client_email` from your JSON → Role: **Viewer** → Add
3. Note your **Property ID** (Admin → Property Settings)

### Step 4 — Grant Search Console Access
1. [search.google.com/search-console](https://search.google.com/search-console) → Settings → Users → Add User
2. Paste the `client_email` → Permission: **Full** → Add

### Step 5 — Add to Vercel
In your Vercel project → **Settings → Environment Variables**, add:

| Variable | Value |
|---|---|
| `GOOGLE_CLIENT_EMAIL` | `desh-reader@your-project.iam.gserviceaccount.com` |
| `GOOGLE_PRIVATE_KEY` | Full private key from JSON (include BEGIN/END lines) |
| `GA_PROPERTY_ID` | Your GA4 Property ID number |
| `GSC_SITE_URL` | `https://drsolankieyehospital.com/` |

Then **Redeploy**. The dashboard will show a green "Live data" badge. ✅

---

## 🔒 Security
- Service account is **read-only** — can't change anything
- Keys stored in Vercel's encrypted vault, never in code
- All API calls run **server-side** — credentials never reach the browser

---

## 💻 Local Dev

```bash
npm install
cp .env.example .env.local   # fill in your values
npm run dev
```

---

## 📁 Structure

```
app/api/analytics/route.ts       ← GA4 live endpoint
app/api/search-console/route.ts  ← GSC live endpoint
components/Dashboard.tsx         ← Full UI (4 tabs)
lib/data.ts                      ← Static fallback data
lib/useLiveData.ts               ← Hook: fetches live, falls back gracefully
.env.example                     ← Copy → .env.local for local dev
```
