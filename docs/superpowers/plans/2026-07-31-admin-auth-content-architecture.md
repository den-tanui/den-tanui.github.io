# Admin Auth & Content Architecture Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace password-based admin auth with GitHub OAuth, re-track content in the same repo, and remove the separate content-repo plumbing.

**Architecture:** GitHub OAuth via NextAuth v5 authenticates the single admin user. Server actions extract the OAuth token from the session to commit content changes directly to the same repo via the GitHub Contents API. Content markdown files live in `content/` tracked in git — no external cloning needed.

**Tech Stack:** Next.js 16, NextAuth v5 (GitHub OAuth provider), GitHub Contents API, gray-matter, next-mdx-remote

---

### Task 1: GitHub OAuth App Setup (Manual)

**This is a one-time manual setup in GitHub's UI — no code changes.**

- [ ] **Step 1: Create OAuth App**

  Go to GitHub Settings → Developer Settings → OAuth Apps → New OAuth App

  | Field | Value |
  |-------|-------|
  | Application name | `Portfolio Admin` |
  | Homepage URL | `https://portfolio-website.vercel.app` |
  | Authorization callback URL | `https://portfolio-website.vercel.app/api/auth/callback/github` |

  Also add for local development:
  - Add a second callback URL later: `http://localhost:3000/api/auth/callback/github`  
    (GitHub OAuth Apps support multiple callback URLs — add it in the OAuth App settings)

- [ ] **Step 2: Copy credentials**

  Copy the generated `Client ID` and generate + copy `Client Secret`. You'll set these as Vercel env vars.

---

### Task 2: Environment Variables

**Files:**
- Modify: `.env` (local dev, gitignored)
- Modify: Vercel dashboard (production)

- [ ] **Step 1: Update local `.env`**

  Replace current content with:

  ```env
  # GitHub OAuth
  AUTH_GITHUB_ID=your_client_id_here
  AUTH_GITHUB_SECRET=your_client_secret_here

  # NextAuth encryption
  AUTH_SECRET=a-random-string-at-least-32-chars-long

  # Vercel deploy hook (set after Vercel project is created)
  NEXT_PUBLIC_VERCEL_DEPLOY_HOOK=
  ```

- [ ] **Step 2: Set Vercel environment variables**

  In Vercel dashboard → Project Settings → Environment Variables, add:
  - `AUTH_GITHUB_ID` — from OAuth App
  - `AUTH_GITHUB_SECRET` — from OAuth App
  - `AUTH_SECRET` — a random 32+ char string
  - `NEXT_PUBLIC_VERCEL_DEPLOY_HOOK` — create in Vercel: Settings → Git → Deploy Hooks → create hook → copy URL

---

### Task 3: Update Auth Config for GitHub OAuth Only

**Files:**
- Modify: `lib/auth.config.ts`

- [ ] **Step 1: Rewrite auth config with GitHub-only provider and token passthrough**

  ```typescript
  import type { NextAuthConfig } from 'next-auth'
  import GitHub from 'next-auth/providers/github'

  export const authConfig: NextAuthConfig = {
    providers: [GitHub],

    pages: {
      signIn: '/admin/login',
    },

    callbacks: {
      authorized({ auth, request: { nextUrl } }) {
        const isLoginPage = nextUrl.pathname === '/admin/login'
        const isAuthPage = nextUrl.pathname.startsWith('/api/auth')

        if (isLoginPage || isAuthPage) return true
        if (nextUrl.pathname.startsWith('/admin')) return !!auth

        return true
      },

      async jwt({ token, account }) {
        // Pass GitHub access token to the JWT
        if (account?.access_token) {
          token.accessToken = account.access_token
        }
        return token
      },

      async session({ session, token }) {
        // Make access token available in server-side session
        session.accessToken = token.accessToken as string
        return session
      },
    },

    trustHost: true,
    secret: process.env.AUTH_SECRET,
  }
  ```

- [ ] **Step 2: Add accessToken type to session**

  Create `lib/auth-types.d.ts`:

  ```typescript
  import 'next-auth'

  declare module 'next-auth' {
    interface Session {
      accessToken?: string
    }
  }
  ```

---

### Task 4: Rewrite Admin Login Page

**Files:**
- Modify: `app/admin/login/page.tsx`
- Keep: `app/admin/login/auth-buttons.tsx`

- [ ] **Step 1: Replace login page with GitHub sign-in**

  ```tsx
  import { signIn } from '@/lib/auth'
  import TerminalPrompt from '@/components/TerminalPrompt'
  import { OAuthButton } from './auth-buttons'

  export default function LoginPage() {
    return (
      <div className="fixed top-10 bottom-8 left-0 right-0 flex items-center justify-center">
        <div className="max-w-sm mx-4 w-full">
          <TerminalPrompt path="~/admin/login" />
          <div className="border border-outline rounded-lg bg-surface-container p-6">
            <h1 className="text-sm font-bold text-on-surface mb-1 text-center">admin login</h1>
            <p className="text-[11px] text-on-surface-muted mb-4 text-center">
              Sign in with your GitHub account to manage content.
            </p>

            <form
              action={async () => {
                'use server'
                await signIn('github', { redirectTo: '/admin' })
              }}
            >
              <OAuthButton provider="github" />
            </form>
          </div>
        </div>
      </div>
    )
  }
  ```

- [ ] **Step 2: Update auth-buttons.tsx**

  Replace content with GitHub-only button. The OAuthButton already exists — it just needs the form wrapper from the login page above.

---

### Task 5: Update GitHub Client for Same-Repo Operations

**Files:**
- Modify: `lib/github-client.ts`

- [ ] **Step 1: Rewrite to target same repo and accept token from caller**

  ```typescript
  /**
   * GitHub Contents API client — writes to the same portfolio repo.
   * Token is provided by the caller (from session or env).
   */
  const API = 'https://api.github.com'
  const OWNER = 'den-tanui'
  const REPO = 'portfolio-website'

  export interface GitHubFile {
    path: string
    content: string
    sha?: string
    message: string
  }

  export async function getFileMeta(
    path: string,
    token: string,
  ): Promise<{ sha: string } | null> {
    const res = await fetch(`${API}/repos/${OWNER}/${REPO}/contents/${path}`, {
      headers: {
        Authorization: `Bearer ${token}`,
        Accept: 'application/vnd.github+json',
      },
    })
    if (res.status === 404) return null
    if (!res.ok) throw new Error(`GitHub API error: ${res.status}`)
    const data = await res.json()
    return { sha: data.sha }
  }

  export async function upsertFile(
    file: GitHubFile,
    token: string,
  ): Promise<boolean> {
    const existing = await getFileMeta(file.path, token)
    const body: Record<string, unknown> = {
      message: file.message,
      content: btoa(file.content),
      branch: 'master',
    }
    if (existing) body.sha = existing.sha

    const res = await fetch(`${API}/repos/${OWNER}/${REPO}/contents/${file.path}`, {
      method: 'PUT',
      headers: {
        Authorization: `Bearer ${token}`,
        Accept: 'application/vnd.github+json',
        'Content-Type': 'application/json',
      },
      body: JSON.stringify(body),
    })
    if (!res.ok) {
      const err = await res.json().catch(() => ({}))
      throw new Error(err.message || `GitHub API error: ${res.status}`)
    }
    return true
  }

  export async function deleteFileFromRepo(
    path: string,
    message: string,
    token: string,
  ): Promise<boolean> {
    const meta = await getFileMeta(path, token)
    if (!meta) return true
    const res = await fetch(`${API}/repos/${OWNER}/${REPO}/contents/${path}`, {
      method: 'DELETE',
      headers: {
        Authorization: `Bearer ${token}`,
        Accept: 'application/vnd.github+json',
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({ message, sha: meta.sha, branch: 'master' }),
    })
    if (!res.ok) {
      const err = await res.json().catch(() => ({}))
      throw new Error(err.message || `GitHub API error: ${res.status}`)
    }
    return true
  }

  export async function triggerDeploy(): Promise<void> {
    const hook = process.env.NEXT_PUBLIC_VERCEL_DEPLOY_HOOK
    if (!hook) return
    await fetch(hook, { method: 'POST' }).catch(() => {})
  }
  ```

  Key changes from the old version:
  - Removed `getRepo()` dynamic resolution — hardcoded to `den-tanui/portfolio-website`
  - Removed `getToken()` — token is passed as a parameter every time
  - Branch changed from `main` to `master` (this repo uses `master`)
  - Removed `CONTENT_REPO` env var references

---

### Task 6: Update Admin Server Actions to Use Session Token

**Files:**
- Modify: `lib/admin-actions.ts`

- [ ] **Step 1: Rewrite admin-actions.ts to extract token from session**

  The key change: instead of `process.env.GITHUB_TOKEN`, call `auth()` and use `session.accessToken`.

  ```typescript
  'use server'

  import { auth } from './auth'
  import { upsertFile, deleteFileFromRepo, triggerDeploy } from './github-client'
  import { revalidatePath } from 'next/cache'

  /* ───────── Types ───────── */

  export interface PostForm {
    title: string
    slug: string
    tags: string
    description: string
    image: string
    featured: boolean
    content: string
  }

  export interface ProjectForm {
    title: string
    slug: string
    tags: string
    languages: string
    description: string
    image: string
    stars: number
    featured: boolean
    content: string
  }

  /* ───────── Helpers ───────── */

  async function getSessionToken(): Promise<string> {
    const session = await auth()
    if (!session?.accessToken) {
      throw new Error('Not authenticated — no OAuth token in session')
    }
    return session.accessToken
  }

  function safeSlug(s: string): string {
    return (
      s
        .toLowerCase()
        .replace(/[^a-z0-9]+/g, '-')
        .replace(/^-|-$/g, '') || 'untitled'
    )
  }

  function buildFrontmatter(data: Record<string, unknown>): string {
    const lines = ['---']
    for (const [key, value] of Object.entries(data)) {
      if (value === undefined || value === null) continue
      if (typeof value === 'string') {
        lines.push(`${key}: "${value.replace(/"/g, '\\"')}"`)
      } else if (typeof value === 'boolean') {
        lines.push(`${key}: ${value}`)
      } else if (typeof value === 'number') {
        lines.push(`${key}: ${value}`)
      } else if (Array.isArray(value)) {
        lines.push(
          `${key}: [${value.map((v) => (typeof v === 'string' ? `"${v}"` : v)).join(', ')}]`,
        )
      }
    }
    lines.push('---')
    return lines.join('\n')
  }

  /* ───────── Auth Guard ───────── */

  async function requireAuth(): Promise<string> {
    const session = await auth()
    if (!session?.accessToken) {
      throw new Error('Unauthorized — you must be signed in to perform this action')
    }
    return session.accessToken
  }

  /* ───────── Blog Posts ───────── */

  export async function createPost(data: PostForm) {
    const token = await requireAuth()
    const slug = safeSlug(data.slug || data.title)
    const tags = data.tags.split(',').map((t) => t.trim()).filter(Boolean)

    const frontmatter = buildFrontmatter({
      title: data.title,
      slug,
      date: new Date().toISOString().split('T')[0],
      tags,
      description: data.description,
      image: data.image || '/images/blog/placeholder.jpg',
      featured: data.featured,
      author: 'den-tanui',
    })

    const mdx = `${frontmatter}\n\n${data.content || ''}`

    await upsertFile(
      {
        path: `content/blog/${slug}.md`,
        content: mdx,
        message: `Add post: ${data.title}`,
      },
      token,
    )

    await triggerDeploy()
    revalidatePath('/blog')
    revalidatePath('/admin')
    return { ok: true, slug }
  }

  export async function updatePost(oldSlug: string, data: PostForm) {
    const token = await requireAuth()
    const slug = safeSlug(data.slug || data.title)
    const tags = data.tags.split(',').map((t) => t.trim()).filter(Boolean)

    const frontmatter = buildFrontmatter({
      title: data.title,
      slug,
      date: new Date().toISOString().split('T')[0],
      tags,
      description: data.description,
      image: data.image || '/images/blog/placeholder.jpg',
      featured: data.featured,
      author: 'den-tanui',
    })

    const mdx = `${frontmatter}\n\n${data.content || ''}`

    if (oldSlug !== slug) {
      await deleteFileFromRepo(
        `content/blog/${oldSlug}.md`,
        `Remove: ${oldSlug} (renamed to ${slug})`,
        token,
      )
    }

    await upsertFile(
      {
        path: `content/blog/${slug}.md`,
        content: mdx,
        message: `Update post: ${data.title}`,
      },
      token,
    )

    await triggerDeploy()
    revalidatePath('/blog')
    revalidatePath(`/blog/${slug}`)
    revalidatePath('/admin')
    return { ok: true, slug }
  }

  export async function deletePost(slug: string) {
    const token = await requireAuth()
    await deleteFileFromRepo(
      `content/blog/${slug}.md`,
      `Delete post: ${slug}`,
      token,
    )
    await triggerDeploy()
    revalidatePath('/blog')
    revalidatePath('/admin')
    return { ok: true }
  }

  /* ───────── Projects ───────── */

  export async function createProject(data: ProjectForm) {
    const token = await requireAuth()
    const slug = safeSlug(data.slug || data.title)
    const tags = data.tags.split(',').map((t) => t.trim()).filter(Boolean)
    const languages = data.languages.split(',').map((l) => l.trim()).filter(Boolean)

    const frontmatter = buildFrontmatter({
      title: data.title,
      slug,
      tags,
      languages,
      description: data.description,
      image: data.image || '/images/projects/placeholder.jpg',
      stars: data.stars || 0,
      featured: data.featured,
      author: 'den-tanui',
    })

    const mdx = `${frontmatter}\n\n${data.content || ''}`

    await upsertFile(
      {
        path: `content/projects/${slug}.md`,
        content: mdx,
        message: `Add project: ${data.title}`,
      },
      token,
    )

    await triggerDeploy()
    revalidatePath('/projects')
    revalidatePath('/admin')
    return { ok: true, slug }
  }

  export async function updateProject(oldSlug: string, data: ProjectForm) {
    const token = await requireAuth()
    const slug = safeSlug(data.slug || data.title)
    const tags = data.tags.split(',').map((t) => t.trim()).filter(Boolean)
    const languages = data.languages.split(',').map((l) => l.trim()).filter(Boolean)

    const frontmatter = buildFrontmatter({
      title: data.title,
      slug,
      tags,
      languages,
      description: data.description,
      image: data.image || '/images/projects/placeholder.jpg',
      stars: data.stars || 0,
      featured: data.featured,
      author: 'den-tanui',
    })

    const mdx = `${frontmatter}\n\n${data.content || ''}`

    if (oldSlug !== slug) {
      await deleteFileFromRepo(
        `content/projects/${oldSlug}.md`,
        `Remove: ${oldSlug} (renamed to ${slug})`,
        token,
      )
    }

    await upsertFile(
      {
        path: `content/projects/${slug}.md`,
        content: mdx,
        message: `Update project: ${data.title}`,
      },
      token,
    )

    await triggerDeploy()
    revalidatePath('/projects')
    revalidatePath(`/projects/${slug}`)
    revalidatePath('/admin')
    return { ok: true, slug }
  }

  export async function deleteProject(slug: string) {
    const token = await requireAuth()
    await deleteFileFromRepo(
      `content/projects/${slug}.md`,
      `Delete project: ${slug}`,
      token,
    )
    await triggerDeploy()
    revalidatePath('/projects')
    revalidatePath('/admin')
    return { ok: true }
  }
  ```

- [ ] **Step 2: Remove duplicate helpers in admin-shared.ts**

  The `safeSlug` and `buildFrontmatter` functions are duplicated in `admin-actions.ts` and `admin-shared.ts`. Optionally remove them from `admin-shared.ts` since the server actions now import their own. (Keep `admin-shared.ts` if you want a shared module for future use — but the server actions don't need it.)

---

### Task 7: Remove Separate Content Repo Plumbing

**Files:**
- Delete: `scripts/prebuild.sh`
- Modify: `vercel.json`
- Modify: `.gitignore`

- [ ] **Step 1: Delete prebuild.sh**

  ```bash
  git rm scripts/prebuild.sh
  ```

  This script is no longer needed because content lives in the same repo — no external cloning required.

- [ ] **Step 2: Simplify vercel.json**

  ```json
  {
    "framework": "nextjs"
  }
  ```

  Removes the custom `buildCommand` — Next.js default build is sufficient since there's no prebuild step.

- [ ] **Step 3: Remove `/content/` from `.gitignore`**

  Delete this line from `.gitignore`:
  ```
  # Content repo (cloned at build time from portfolio-content)
  /content/
  ```

---

### Task 8: Re-track Content in Git

**Files:**
- Re-add: `content/` directory to git tracking

- [ ] **Step 1: Re-add content files to git**

  ```bash
  git add content/
  git commit -m "feat: track content in-repo as markdown source of truth"
  ```

  This re-tracks all existing content files (`content/about.mdx`, `content/blog/*.mdx`, `content/projects/*.mdx`).

- [ ] **Step 2: Optionally rename .mdx files to .md for consistency**

  The current content files use `.mdx` extension but the admin panel writes `.md`. They both work (content.ts reads both), but for consistency you may want to rename them. This is optional — the system works with either.

---

### Task 9: Update Admin Page and Clean Up Static Export Workarounds

**Files:**
- Modify: `app/admin/page.tsx`
- Modify: `app/api/auth/[...nextauth]/route.ts`

- [ ] **Step 1: Remove `force-static` from admin page**

  ```tsx
  import { getBlogPosts, getProjects } from '@/lib/content'
  import AdminClient from './AdminClient'

  export default async function AdminPage() {
    const posts = getBlogPosts()
    const projects = getProjects()

    return <AdminClient posts={posts} projects={projects} />
  }
  ```

  Remove the `export const dynamic = 'force-static'` line — on Vercel this page is now server-rendered behind auth middleware.

- [ ] **Step 2: Clean up auth route**

  ```typescript
  import { handlers } from '@/lib/auth'

  export const { GET, POST } = handlers
  ```

  Remove `force-static` and `generateStaticParams` — this route runs on Vercel's server.

---

### Task 10: Update GitHub Actions Workflows

**Files:**
- Modify: `.github/workflows/nextjs.yml` (GitHub Pages deploy — optional to keep)
- Modify: `.github/workflows/ci.yml`

- [ ] **Step 1: Update CI workflow to remove GITHUB_TOKEN dependency**

  The CI workflow currently passes `GITHUB_TOKEN` to `npm ci`:

  ```yaml
  - name: Install dependencies
    run: npm ci
  - name: Build with Next.js
    run: npm run build
  ```

  Remove the `env: GITHUB_TOKEN` block from `ci.yml`. Content is now in-repo, so no cloning is needed at build time.

- [ ] **Step 2: Keep or remove GitHub Pages workflow**

  The GitHub Pages workflow can still work — it builds a static export of the public pages. But the admin panel won't work on the static export. If you want to keep GitHub Pages as a fallback public site:

  - Add `output: 'export'` to `next.config.ts` only if needed
  - Accept that `/admin` will show "auth unavailable" on the Pages build

  Simplest approach: delete `nextjs.yml` and use Vercel exclusively. Vercel is the primary target.

---

### Task 11: Build and Verify

- [ ] **Step 1: Run typecheck**

  ```bash
  npm run typecheck
  ```

  Expected: passes with no errors. If there are type errors related to the session augmentation, verify that `lib/auth-types.ts` is properly loaded (it should be auto-included by tsconfig.json).

- [ ] **Step 2: Run build**

  ```bash
  npm run build
  ```

  Expected: builds successfully. Content files are read from `content/` directory, pages are generated via `generateStaticParams`.

- [ ] **Step 3: Test locally**

  ```bash
  npm run dev
  ```

  Visit `http://localhost:3000/admin` — should redirect to `/admin/login` which shows the "sign in with GitHub" button. Clicking it initiates the GitHub OAuth flow.
