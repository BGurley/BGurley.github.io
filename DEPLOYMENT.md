# Deployment Guide

How to deploy this site to GitHub Pages and point your GoDaddy domain at it.

---

## Part 1 — Push to GitHub

If you haven't already, create a new repo on GitHub and push these files:

```bash
cd path/to/bybrandon
git init
git add .
git commit -m "Initial portfolio site"
git branch -M main
git remote add origin https://github.com/BGurley/bybrandon.git
git push -u origin main
```

> **Naming tip:** If you name the repo `BGurley.github.io` (matching your username), GitHub serves it at `https://bgurley.github.io` automatically. Any other repo name works too — it just lives at `https://bgurley.github.io/<repo-name>`. Either way, custom domains work the same.

---

## Part 2 — Enable GitHub Pages

1. Go to your repo on GitHub
2. Click **Settings** → **Pages** (in the left sidebar)
3. Under **Source**, select:
   - **Branch:** `main`
   - **Folder:** `/ (root)`
4. Click **Save**

GitHub will build and deploy the site. After ~30 seconds, you'll see a green box with your URL — something like `https://bgurley.github.io/bybrandon/`. Click it. The site should be live.

From now on, every push to `main` redeploys automatically. That's your CI/CD.

---

## Part 3 — Point your GoDaddy domain at GitHub Pages

This is the part with the most moving parts. Take it slow.

### 3a. Add a CNAME file to your repo

GitHub Pages needs to know which custom domain belongs to this site. The way to tell it is a file literally named `CNAME` (no extension) at the root of your repo, containing just your domain.

Create it locally:

```bash
echo "bybrandon.dev" > CNAME
git add CNAME
git commit -m "Add custom domain"
git push
```

> Replace `bybrandon.dev` with whatever your actual domain is. Don't include `https://` or `www.` — just the bare domain.

### 3b. Configure DNS at GoDaddy

Log in to GoDaddy → **My Products** → find your domain → click **DNS** (or "Manage DNS").

You need to add **two types of records**: `A` records (so the apex domain works) and a `CNAME` record (so `www.` works).

**Delete any existing `A` records for `@`** (the apex) first — GoDaddy adds a "parked" one by default.

Then add these:

| Type | Name | Value | TTL |
|------|------|-------|-----|
| A | @ | 185.199.108.153 | 1 hour |
| A | @ | 185.199.109.153 | 1 hour |
| A | @ | 185.199.110.153 | 1 hour |
| A | @ | 185.199.111.153 | 1 hour |
| CNAME | www | bgurley.github.io | 1 hour |

> Those four IPs are GitHub Pages' official servers. The CNAME for `www` should point to **your GitHub username** + `.github.io` — not the repo name.

Save the records.

### 3c. Configure the custom domain in GitHub

1. Back in your repo → **Settings** → **Pages**
2. In the **Custom domain** field, type your domain (e.g. `bybrandon.dev`)
3. Click **Save**
4. ✅ Check the **Enforce HTTPS** checkbox once it becomes available (it can take a few minutes — GitHub provisions a free SSL cert via Let's Encrypt in the background)

---

## Part 4 — Wait, then verify

DNS propagation typically takes a few minutes, but can take up to 24 hours in worst cases. To check progress:

```bash
# Check DNS resolution
dig bybrandon.dev +short
# Should return the four GitHub IPs above

# Or check via web:
# https://www.whatsmydns.net/#A/bybrandon.dev
```

Once it resolves correctly:
- `https://bybrandon.dev` → your site ✅
- `https://www.bybrandon.dev` → redirects to apex ✅
- Padlock icon in the browser (HTTPS) ✅

---

## Troubleshooting

**"There's a green box but my custom domain shows 404"**
DNS hasn't propagated yet. Wait. Check with `dig`.

**"Enforce HTTPS checkbox is greyed out"**
GitHub is still provisioning the SSL cert. Can take 15min – a few hours. Come back later.

**"The site loads but CSS is broken"**
Make sure all your `<link>` and `<a href>` paths are relative (e.g. `styles.css`, not `/styles.css`). If you used the repo-name URL style (`bgurley.github.io/bybrandon/`), absolute paths starting with `/` will break.

**"I changed the CNAME file and GitHub Pages broke"**
The CNAME file in the repo and the custom domain in Pages settings need to match exactly. If they drift, GitHub gets confused. Set it in one place and let the other sync.

---

## Updates from here on

Every change is just:

```bash
git add .
git commit -m "Update projects"
git push
```

~30 seconds later, it's live. No SSH, no `sudo systemctl restart`, no broken nginx config at 11pm. That's the deal.
