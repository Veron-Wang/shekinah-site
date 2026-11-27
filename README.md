# Shekinah website

A tiny static website for the Shekinah app — just a home page and the Privacy
Policy. It is hosted for free on GitHub Pages. No code to run, no server, no
account needed to view it.

Files in this folder:

- `index.html` — the home page (app name, tagline, links to Privacy and Terms)
- `privacy.html` — the full Privacy Policy
- `README.md` — this file (the setup steps below)

## Setup steps

Follow these in order. You only need a web browser — nothing to install.

### 1. Create a GitHub account (if you don't have one)

- Go to https://github.com and click **Sign up**.
- It is free. Pick a username, enter your email, and set a password.
- Confirm your email when GitHub asks.

### 2. Create a new public repository

- After signing in, click the **+** in the top-right corner, then **New repository**.
- Repository name: `shekinah-site` (suggested — you can pick another name, but
  the web address in step 5 will change to match it).
- Choose **Public** (GitHub Pages on a free account needs a public repo).
- Leave "Add a README file" **unchecked** — you will upload the files yourself
  in the next step.
- Click **Create repository**.

### 3. Upload these three files to the repository

- On the new repository page, click **uploading an existing file** (or the
  **Add file** button, then **Upload files**).
- Drag in all three files from this folder: `index.html`, `privacy.html`,
  and `README.md`. Make sure they land in the **root** of the repository
  (not inside a subfolder).
- Click **Commit changes**.

### 4. Turn on GitHub Pages

- In the repository, click **Settings** (top menu bar).
- On the left sidebar, click **Pages**.
- Under **Build and deployment**, set **Source** to **Deploy from a branch**.
- Set **Branch** to **main** and the folder to **/(root)**, then click **Save**.
- Wait a minute or two. GitHub will show a message like "Your site is live"
  at the top of the Pages settings.

### 5. Your website address

Your site will be at:

```
https://<username>.github.io/shekinah-site/
```

Replace `<username>` with your own GitHub username. For example, if your
username is `veronwang`, the address is
`https://veronwang.github.io/shekinah-site/`.

The Privacy Policy will be at:

```
https://<username>.github.io/shekinah-site/privacy.html
```

Open both addresses in your browser to check they load. If a page shows a
404, wait a few more minutes and refresh — GitHub Pages can take a little
while the first time.

### 6. (Optional, later) Use a custom domain — shekinah.app

Only do this if you buy the domain `shekinah.app`. Until then, skip it.

1. Buy `shekinah.app` from a domain registrar (for example Cloudflare,
   Namecheap, or GoDaddy).
2. In this repository, create a file named exactly `CNAME` (no file
   extension) containing one line: `shekinah.app`, then commit it.
3. In the repository **Settings → Pages**, enter `shekinah.app` in the
   **Custom domain** box and save.
4. At your registrar, add the DNS records GitHub tells you to add (A records
   pointing to GitHub Pages, or a CNAME to `<username>.github.io`).
5. Wait for DNS to take effect (usually minutes to a few hours), then check
   that `https://shekinah.app` loads, and tick **Enforce HTTPS** in Pages
   settings once it appears.

### 7. After the site is live — update the app links

The app's paywall currently points at placeholder addresses:

- `https://shekinah.app/terms`
- `https://shekinah.app/privacy`

Once the GitHub Pages site is live, those placeholders need to be replaced
with the real addresses:

- Terms: the Apple Standard EULA link
  (`https://www.apple.com/legal/internet-services/itunes/dev/stdeula/`)
- Privacy: `https://<username>.github.io/shekinah-site/privacy.html`
  (or `https://shekinah.app/privacy.html` if you set up the custom domain
  in step 6).

Tell Buddy the live Pages URL and he will swap the links in the app.

## Updating the site later

To change anything (for example, a new version of the Privacy Policy), just
upload the updated file to the repository the same way as step 3 — GitHub
Pages rebuilds automatically, usually within a minute.
