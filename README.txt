
# MAJA Soccer Static Site

This folder contains a single-file static website (`index.html`) ready to host anywhere (GitHub Pages, Cloudflare Pages, Surge, etc.).

## Local preview
Just double-click `index.html` to open it in your browser.

## GitHub Pages (free)
1) Create a new repo (e.g., `maja-soccer-site`).
2) Upload `index.html` to the root of the repo on the `main` branch.
3) Go to **Settings → Pages**. Under "Build and deployment", choose **Deploy from a branch**. Select `main` and `/ (root)`. Save.
4) Wait ~1 minute. Your site will appear at: `https://<your-user>.github.io/maja-soccer-site/`.

## Cloudflare Pages (free tier)
1) Go to **Pages → Create a project → Upload assets** and select this folder.
2) Leave build settings empty. Deploy. You'll get a `*.pages.dev` URL.

## Point your custom domain (optional)
- In your domain DNS, create a CNAME pointing `www.majasoccer.com` to your hosting URL (e.g., `<your-user>.github.io`). 
- Set up HTTPS in your host's dashboard.
