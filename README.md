# Kathiresan Palanisamy — Portfolio

Personal portfolio site built with vanilla HTML, CSS, and JavaScript. No build step, no dependencies. Drop on GitHub Pages and it just works.

## Live Preview Locally

Just open `index.html` in any browser, or run a tiny static server:

```bash
# Python 3
python3 -m http.server 8000
# then visit http://localhost:8000

# OR Node.js
npx serve .
```

## Deploy to GitHub Pages — Step by Step

You have two options. **Option A** is the easiest if you've never used Git from the terminal. **Option B** is faster if you already use Git.

---

### Option A — Web Upload (no terminal needed)

1. **Go to** [github.com/new](https://github.com/new) and sign in.
2. **Create a new repository** with these settings:
   - Repository name: `kathiresan-portfolio` (or `<your-username>.github.io` if you want it at the root URL — see note below)
   - Visibility: **Public** (required for free GitHub Pages)
   - Leave "Add a README" **unchecked** (we already have one)
3. After creating, click **"uploading an existing file"** on the empty-repo page.
4. Drag both `index.html` and `README.md` from this folder into the upload box.
5. Click **Commit changes**.
6. Go to **Settings → Pages** (left sidebar).
7. Under **"Build and deployment"**:
   - Source: **Deploy from a branch**
   - Branch: **main** / folder: **/ (root)**
   - Click **Save**.
8. Wait ~1 minute. Refresh the Pages settings page — your site URL appears at the top.

The URL will be:
- `https://<your-username>.github.io/kathiresan-portfolio/` for a project repo, OR
- `https://<your-username>.github.io/` if you named the repo `<your-username>.github.io`

---

### Option B — Git Command Line

```bash
# 1. Move into this folder
cd "/Users/bolt/Documents/Claude/Projects/kathir"

# 2. Initialize git (skip if already a repo)
git init -b main

# 3. Stage and commit
git add index.html README.md
git commit -m "Initial portfolio site"

# 4. Create the GitHub repo from the web UI first (Option A steps 1-2),
#    then connect it:
git remote add origin https://github.com/<your-username>/kathiresan-portfolio.git

# 5. Push
git push -u origin main
```

Then enable Pages in **Settings → Pages → Source: Deploy from branch → main → / (root) → Save**.

---

## Custom Domain (optional)

If you own a domain (e.g., `kathiresan.dev`):

1. Add a file named `CNAME` in the repo root with one line: `kathiresan.dev`
2. In your domain registrar, add a CNAME DNS record pointing to `<your-username>.github.io`
3. In GitHub Settings → Pages, enter the custom domain and save. Enable "Enforce HTTPS" once SSL is provisioned (5–15 min).

---

## What's in the Site

- **Hero** — animated typewriter, particle-network background, gradient name
- **About** — 2-column layout with stats cards (years, microservices shipped, etc.)
- **Skills** — categorized pill grid (Languages, Frameworks, Cloud, Databases, etc.)
- **Experience timeline** — vertical timeline with scroll-triggered reveal animations
- **Projects** — 6 project cards (GM Financials, IoT Access Mgmt, SCPAY, Unisys, EnMeds, EnMart) with stats and tech tags
- **Contact** — email/phone/LinkedIn/GitHub links
- Mobile responsive with hamburger menu
- Dark theme with cyan/purple/pink gradient accents
- Cursor glow effect on desktop

## Updating Content

All content lives in `index.html` — search for the section you want and edit the HTML directly. Common edits:

- **Phone / Email** — find `Write2kathi@gmail.com` and `+917010804514`
- **LinkedIn / GitHub URLs** — find `linkedin.com/` and `github.com/` in the contact section
- **Stats numbers** — search for `<div class="stat-num">`
- **Typewriter phrases** — JavaScript at bottom, look for the `phrases` array

## License

Personal use. Feel free to fork and adapt.
