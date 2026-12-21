# HDFC Bank PIXEL Credit Card Landing Page

A lightweight static landing page for the HDFC Bank PIXEL Credit Card online application.

## Project Structure

```text
.
├── index.html                  # Main landing page
├── public/
│   └── images/
│       └── horiban.png         # Hero banner image
├── render.yaml                 # Render Static Site Blueprint configuration
└── README.md
```

## Local Preview

Since this is a pure static site with no build step, you can open `index.html` directly in your browser or serve it locally with any static server, for example:

```bash
npx serve .
```

## Deploying on Render

This repository includes a `render.yaml` Blueprint for a Render Static Site:

- **Branch**: `main`
- **Build Command**: *(none)*
- **Publish Directory**: `.`

To deploy:
1. Sign in to the [Render Dashboard](https://dashboard.render.com).
2. Click **New +** → **Blueprint** (or **Static Site**).
3. Connect your GitHub account and grant Render's GitHub App access to this private repository (`AniruddhaMagar/creditcard`).
4. Deploy from the `main` branch.
