# Louis Wand Portfolio

A single-file static portfolio site. No build step.

## Structure

```
.
├── images/
│   └── profile.jpg
├── index.html
├── vercel.json
└── README.md
```

## Adding your profile photo

1. Save your photo as `profile.jpg` inside the `images/` folder.
2. The hero crops it to a 120px circle, so a square image (around 400 x 400 or larger) works best.

## Editing copy

All content lives directly in `index.html`. There is no CMS and no build step. Open the file, edit the text, save.

## Deploying on Vercel

### Option 1: Vercel CLI

1. Install the Vercel CLI if you do not have it:
   ```bash
   npm i -g vercel
   ```
2. From this folder, run:
   ```bash
   vercel
   ```
   Follow the prompts. The first deploy creates a preview URL.
3. When you are ready to publish to production:
   ```bash
   vercel --prod
   ```

### Option 2: Git + Vercel dashboard

1. Push this folder to a GitHub, GitLab, or Bitbucket repo.
2. Go to [vercel.com/new](https://vercel.com/new) and import the repo.
3. Leave the framework preset as **Other** and the build settings empty. The included `vercel.json` handles configuration.
4. Click **Deploy**. Every push to the main branch redeploys automatically.

### Custom domain

In the Vercel project dashboard, go to **Settings → Domains** and add your domain. Follow the DNS instructions Vercel provides.

## What `vercel.json` does

- `cleanUrls`: strips `.html` from URLs.
- `trailingSlash: false`: keeps URLs canonical without a trailing slash.
- Cache headers: tells browsers to cache images aggressively.
- Security headers: sets sensible defaults (`X-Content-Type-Options`, `Referrer-Policy`).
