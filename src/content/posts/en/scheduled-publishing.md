---
translationKey: scheduled-publishing
title: '[Building a Blog] How to Add Free Scheduled Publishing to a Static Blog (Astro + GitHub Actions + Cloudflare Pages)'
subtitle: ''
description: Publish future-dated posts automatically while you sleep—at $0/month using build-time date filtering, an hourly GitHub Actions cron, and a Cloudflare Pages Deploy Hook.
date: 2026-12-19
lang: en
category: projects
tags:
  - Astro
  - CloudflarePages
  - GitHubActions
  - SveltiaCMS
  - StaticSite
  - VibeCoding
draft: true
cover: /images/posts/scheduled-publishing-cover.jpg
coverAlt: ''
---

![Neuroni greeting](/stickers/happy.svg)

When you move from a hosted blogging platform (like Tistory, Ghost, or WordPress) to a self-built static site powered by **Astro + Cloudflare Pages + Sveltia CMS**, everything feels fast, clean, and free—until you want to **schedule a post for tomorrow morning**.

> **Key Takeaway:** Static sites only update when they are rebuilt. By combining **build-time date filtering** with an hourly **GitHub Actions cron workflow** that pings a **Cloudflare Pages Deploy Hook**, you get completely free ($0/month) scheduled publishing.

Here is the exact two-part setup running on Vibe Lab Notes today.

---

## 1. Why Static Blogs Need a Rebuild Trigger

![Thinking Neuroni](/stickers/thinking.svg)

A static site generator builds plain HTML files once during deployment and serves them directly from Cloudflare's edge network. Even if you write a post with `date: 2026-12-20` and filter out future-dated posts in your Astro code, nothing will magically appear on December 20 unless **a fresh build runs after that date arrives**.

That means scheduled publishing on a static blog requires two simple pieces:

| Component | Role | Cost |
| :--- | :--- | :---: |
| **1. Build-Time Date Filter (Astro)** | Hides any post whose `date` is in the future when building the site | $0 |
| **2. Hourly Rebuild Trigger (GitHub Actions → Cloudflare Deploy Hook)** | Automatically triggers a rebuild every hour so newly due posts go live within ~1 hour | $0 |

---

## 2. Setting Up the Deploy Hook & GitHub Actions Secret

![Idea Neuroni](/stickers/idea.svg)

1. **Create a Cloudflare Pages Deploy Hook**
   - In the Cloudflare dashboard, go to **Workers & Pages → your blog project → Settings → Build → Deploy Hooks**.
   - Click **Add deploy hook**, give it a clear name (e.g., `scheduled-publish`), select your `main` branch, and copy the generated webhook URL.

2. **Store the Hook URL Safely in GitHub Secrets**
   - Never paste a Deploy Hook URL directly into your repository code or public chats—anyone with that URL could trigger unlimited builds.
   - Instead, open your GitHub repo and go to **Settings → Secrets and variables → Actions → New repository secret**.
   - Save the URL under a secret name such as `CLOUDFLARE_DEPLOY_HOOK`.

3. **Add an Hourly Cron Workflow**
   - Add a tiny GitHub Actions workflow under `.github/workflows/` that runs on an hourly cron schedule (`0 * * * *`) and sends an empty `POST` request to `${{ secrets.CLOUDFLARE_DEPLOY_HOOK }}`.
   - Click **Run workflow** once manually in the GitHub **Actions** tab to verify that Cloudflare Pages starts a fresh build immediately.

Because each webhook trigger takes only a few seconds to execute, it stays comfortably inside GitHub Actions' free monthly minutes—keeping total running cost at **$0**.

---

## 3. Bonus: Showing `[Scheduled]` in Sveltia CMS

Once scheduled publishing works, you'll notice one small UX quirk in Sveltia CMS: a future-dated post with `draft: false` still displays as `[Published]` in the collection list, because Sveltia's `summary` template doesn't compare dates against `today`.

To fix that, we added a tiny `MutationObserver` script to `public/admin/index.html` that checks each list item's `YYYY-MM-DD` date against today's date and automatically swaps `[Published]` to **`[Scheduled]`** (and `[발행]` to **`[예약]`**) in the admin UI—without touching any frontmatter.

---

## Summary

![Thumbs-up Neuroni](/stickers/thumbs-up.svg)

- **Build-time date filtering** keeps future-dated posts hidden until their publish date.
- **GitHub Actions hourly cron + Cloudflare Pages Deploy Hook** automatically rebuilds the site so scheduled posts go live while you sleep—for **$0/month**.
- Always store the Deploy Hook URL in **GitHub Actions Secrets**, never in source code.
