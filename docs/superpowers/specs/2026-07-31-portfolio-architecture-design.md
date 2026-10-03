# Portfolio Architecture — Admin, Auth & Content Design

Date: 2026-07-31

## Overview

Architecture design for a terminal-themed portfolio website with admin CRUD, GitHub OAuth authentication, and in-repo markdown content. Built with Next.js 16, hosted on Vercel.

## Decisions

### 1. Hosting: Vercel

Chosen over GitHub Pages because:
- Admin panel requires server-side session (NextAuth)
- Server actions need a Node.js runtime
- Git clone/API calls work natively

### 2. Auth: GitHub OAuth via NextAuth

- Single admin login (den-tanui) authenticates via GitHub OAuth
- NextAuth v5 Credentials provider not used — GitHub OAuth only
- Admin access gated by GitHub user ID check in callback
- OAuth token stored in encrypted session cookie
- Local dev: same OAuth flow with `localhost` callback URL

### 3. Content: Markdown in Same Repo

- Source of truth: `content/` directory tracked in git
- Standardized on `.md` extension (admin writes `.md`)
- Frontmatter via gray-matter for metadata
- Body rendered via `next-mdx-remote/rsc` with custom components
- Git provides full version history and attribution

### 4. Admin CRUD: GitHub Contents API

- Server actions use the admin's OAuth token from session
- Commits to the same repo (`den-tanui/portfolio-website`)
- Auto-triggers Vercel deploy hook after write
- Changes appear live after ~30s redeploy

### 5. Secrets: Vercel Environment Variables Only

| Variable | Source | Used for |
|----------|--------|----------|
| `AUTH_GITHUB_ID` | GitHub OAuth App | OAuth client identifier |
| `AUTH_GITHUB_SECRET` | GitHub OAuth App | OAuth client secret |
| `AUTH_SECRET` | Auto-generated | NextAuth session encryption |
| `NEXT_PUBLIC_VERCEL_DEPLOY_HOOK` | Vercel | Trigger rebuild after admin edit |

- No `GITHUB_TOKEN` PAT needed
- No `ADMIN_PASSWORD` needed
- No `.env` file committed (gitignored by `.env*`)

## Architecture

### Data Flow: Read Path (Build Time)

```
content/<type>/<slug>.md
    │
    ▼
lib/content.ts
    ├── gray-matter parses frontmatter
    ├── reads body as markdown string
    └── returns typed objects (BlogPost | Project)
    │
    ▼
app/<type>/[slug]/page.tsx
    ├── calls getBlogPost(slug) / getProject(slug)
    └── renders via <MDXRemote source={...} />
```

### Data Flow: Write Path (Admin Edit)

```
Admin browser
    │
    ▼
Server action (lib/admin-actions.ts)
    ├── reads OAuth token from session
    ├── constructs .md with frontmatter + body
    ├── PUT to GitHub Contents API
    │   → repos/den-tanui/portfolio-website/contents/content/<type>/<slug>.md
    └── POST to Vercel deploy hook
    │
    ▼
Vercel rebuilds → new content live ~30s
```

### Auth Flow

```
User visits /admin/* ──→ proxy.ts (middleware) ──→ Check session
                                                       │
                                          ┌────────────┴────────────┐
                                          ▼                         ▼
                                    Has session              No session
                                          │                         │
                                          ▼                         ▼
                                    /admin/dashboard       Redirect /admin/login
                                                                   │
                                                                   ▼
                                                          GitHub OAuth page
                                                          "Authorize portfolio"
                                                                   │
                                                              User approves
                                                                   │
                                                                   ▼
                                                          Callback to Vercel
                                                          NextAuth exchanges code
                                                          for token → creates session
                                                                   │
                                                                   ▼
                                                          Redirect /admin
```

## Content Model

### Blog Post
```markdown
---
title: "Post Title"
slug: post-slug
date: 2026-07-31
tags: [tag1, tag2]
description: "Short preview text"
image: /images/blog/post-slug.jpg
featured: false
author: "den-tanui"
---

Body content... supports markdown, code blocks, images.
```

### Project
```markdown
---
title: "Project Name"
slug: project-slug
tags: [react, nextjs]
languages: [typescript]
description: "Project description"
image: /images/projects/project-slug.jpg
stars: 42
featured: false
author: "den-tanui"
repo_url: https://github.com/den-tanui/project
---

Body content or empty (auto-fetches README from repo_url).
```

## File Structure (Changes)

### New / Modified Files

| File | Change | Purpose |
|------|--------|---------|
| `content/` | Re-track in git (remove from .gitignore) | Source of truth for content |
| `lib/auth.config.ts` | Keep GitHub provider, drop Credentials | Single admin login via GitHub OAuth |
| `lib/admin-actions.ts` | Use session token instead of GITHUB_TOKEN env var | Write to same repo as authenticated user |
| `.gitignore` | Remove `/content/` line | Track content in repo |
| `scripts/prebuild.sh` | Delete | No external cloning needed |
| `vercel.json` | Simplify build command | Remove prebuild |
| `.github/workflows/` | Update or remove Pages workflow | Vercel is primary deployment |

### Removed

- `scripts/prebuild.sh` — no external content to clone
- `lib/github-client.ts` — replaced by direct GitHub API calls with session token (or simplified)

### Kept as-is

- `lib/content.ts` — build-time MDX reading
- `app/admin/AdminClient.tsx` — CRUD client UI
- `app/admin/page.tsx` — admin dashboard
- `app/blog/`, `app/projects/`, `app/about/` — public pages
- `components/`, `hooks/`, `context/` — UI layer
- `proxy.ts` — NextAuth middleware

## Vercel Setup (One-Time)

1. Connect `den-tanui/portfolio-website` repo to Vercel
2. Set env vars in Vercel dashboard:
   - `AUTH_GITHUB_ID`
   - `AUTH_GITHUB_SECRET`
   - `AUTH_SECRET`
   - `NEXT_PUBLIC_VERCEL_DEPLOY_HOOK`
3. Configure auto-deploy on push to master
4. Create deploy hook in Vercel: Settings → Git → Deploy Hooks

## GitHub OAuth App Setup (One-Time)

1. Go to GitHub Settings → Developer Settings → OAuth Apps → New OAuth App
2. Application name: "Portfolio Admin"
3. Homepage URL: `https://portfolio-website.vercel.app`
4. Authorization callback URL: `https://portfolio-website.vercel.app/api/auth/callback/github`
5. For local dev, add second callback: `http://localhost:3000/api/auth/callback/github`
6. Copy `Client ID` → AUTH_GITHUB_ID
7. Generate `Client Secret` → AUTH_GITHUB_SECRET
