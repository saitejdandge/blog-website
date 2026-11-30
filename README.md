# blog-website

Quartz v5 site for https://blog.saitej.me. Content lives in
[`saitejdandge/blog`](https://github.com/saitejdandge/blog) and is checked out into `content/` at build time.

## Deploy

`.github/workflows/deploy.yml` runs on:

- push to `main` (site/theme changes)
- `repository_dispatch` of type `blog-updated` (sent by the blog repo on every push)
- manual `workflow_dispatch`

## Local preview

```bash
git clone https://github.com/saitejdandge/blog content
npm ci
npx quartz build --serve
```

## One-time setup

- Settings > Pages > Source: GitHub Actions; custom domain `blog.saitej.me`; enforce HTTPS.
- DNS (GoDaddy): `CNAME` record `blog` -> `saitejdandge.github.io`.
- If the blog repo is private, add secret `BLOG_READ_TOKEN` (fine-grained PAT, Contents: read on the blog repo).
