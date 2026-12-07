# Tools Setup From Scratch: Cinematic Burger Website

This guide assumes a fresh Windows machine: no dev tools, no accounts, no Claude skills or connectors, nothing deployed. Work through it top to bottom. Each step ends with a check so you know it worked.

---

## Step 1: Create the accounts (browser, ~15 min)

| Account | Why you need it | Cost |
| --- | --- | --- |
| **Claude** (Pro or Max plan) | Claude Code builds the site with you | Paid plan |
| **GitHub** | Stores the code; Vercel deploys from it | Free |
| **Vercel** | Hosts the site on a public URL. **Sign up with "Continue with GitHub"** so they're linked from day one | Free (Hobby) |
| **AI image generator** (pick one: ChatGPT/GPT Image, Midjourney, Google Nano Banana…) | Makes the keyframe stills: burger, ingredients, grill, restaurant | Usually paid |
| **AI video generator** (pick one: Kling, Google Veo, Runway, or a RunPod GPU for open models) | Turns those stills into short cinematic clips | Pay per clip or per GPU hour |
| **Domain registrar** (optional: Cloudflare, Namecheap, Porkbun) | A custom address like `yourburger.com` | ~$10–15/yr |

> Hobby is for personal and non-commercial projects. A real restaurant's live site should move to Vercel Pro.

---

## Step 2: Install the developer tools (PowerShell, ~10 min)

Windows 11 ships with **winget**, the built-in package manager. Open **PowerShell** and run these one at a time.

**Node.js** runs the build tools and the local preview server:

```powershell
winget install OpenJS.NodeJS.LTS
```

**Git** tracks every change so you can roll back:

```powershell
winget install Git.Git
```

**GitHub CLI** creates repos and pushes from the terminal:

```powershell
winget install GitHub.cli
```

**VS Code** lets you read and tweak the code:

```powershell
winget install Microsoft.VisualStudioCode
```

**FFmpeg** cuts video clips and exports them as image frames for scroll playback:

```powershell
winget install Gyan.FFmpeg
```

**Close PowerShell and open a new window** so it picks up the new tools, then install the two Node-based tools.

**pnpm** is a faster package manager than npm:

```powershell
npm install -g pnpm
```

**Vercel CLI** deploys from the terminal:

```powershell
npm install -g vercel
```

### ✅ Check: every line should print a version number

```powershell
node -v; pnpm -v; git --version; gh --version; code --version; ffmpeg -version; vercel --version
```

---

## Step 3: Connect the tools to your accounts

**Set your Git identity**, which is stamped on every commit (use your own name and the email on your GitHub account):

```powershell
git config --global user.name "Your Name"; git config --global user.email "you@example.com"
```

**Log in to GitHub.** Choose *GitHub.com → HTTPS → Login with a web browser*:

```powershell
gh auth login
```

**Log in to Vercel** (pick *Continue with GitHub*):

```powershell
vercel login
```

### ✅ Check

```powershell
gh auth status; vercel whoami
```

---

## Step 4: Install Claude Code

Either option works:

- **Desktop app (easiest):** download the Claude desktop app from claude.ai/download, sign in, and open the **Code** tab.
- **Terminal:**

```powershell
irm https://claude.ai/install.ps1 | iex
```

Then open the project folder and run `claude`. You'll sign in the first time.

### ✅ Check

Ask Claude: *"Which version of Node do I have installed?"* It should run `node -v` and answer.

---

## Step 5: Give Claude skills (design and motion know-how)

A **skill** is a folder of instructions that Claude loads when a task calls for it. Out of the box Claude can build a website. Skills make it build *this kind* of website well: cinematic motion, strong art direction, no generic "AI look".

We install skills with the **Skills CLI** (`npx skills`), the package manager for the open skills directory at [skills.sh](https://skills.sh). Run every command **from inside the project folder**: skills land in `.claude\skills\` for this project only, and each install is recorded in `skills-lock.json`.

### 5a. Install the "mother skill": find-skills

`find-skills` teaches Claude to search skills.sh, vet what it finds (install count, source, GitHub stars) and install the right skill whenever a task needs one.

```powershell
npx skills add vercel-labs/skills --skill find-skills -a claude-code -y
```

From now on you can just ask Claude *"find me a skill for X"*.

### 5b. Install the website-building skills

These were found with find-skills and all pass its quality bar: 1K+ installs, reputable repo.

| Skill | Source | What it adds |
| --- | --- | --- |
| `frontend-design` | anthropics/skills | Anthropic's official skill for bold, non-generic frontend design |
| `design-taste-frontend` ("taste") | leonxlnx/taste-skill | Anti-slop design system plus browser-based quality checks |
| `impeccable` | pbakaus/impeccable | Deep design system: critique, polish, typography, color, layout |
| `unslop` | cursor/plugins | Removes the "AI-made" look (gradients, glows, emoji labels…) |
| `ui-ux-pro-max` | nextlevelbuilder/ui-ux-pro-max-skill | Searchable library of palettes, font pairings and UX rules |
| `emil-design-eng` | emilkowalski/skills | UI polish and animation taste from Emil Kowalski |
| `wireframe-spec` | owl-listener/designer-skills | Wireframes and layout specs before high-fidelity design |
| `gsap-core`, `gsap-scrolltrigger`, `gsap-timeline`, `gsap-performance` | greensock/gsap-skills | Official GSAP skills for scroll animation done right |
| `cinematic-gsap-lenis-motion-system` | mengto/skills | Cinematic GSAP + Lenis motion: pinning, parallax, reveals |
| `scroll-scrubbed-visual-sequence` | mengto/skills | Plays a film frame by frame on scroll (our hero technique) |
| `build-awwwards-quality-sites` | mengto/skills | Art direction and motion for premium, award-level sites |
| `astro` | astrolicious/agent-skills | Astro framework commands, project structure, Vercel deploy |
| `web-design-guidelines` | vercel-labs/agent-skills | Vercel's UI review checklist |
| `accessibility` | addyosmani/web-quality-skills | WCAG accessibility checks |

Install them (one command per source repo):

```powershell
npx skills add anthropics/skills --skill frontend-design -a claude-code -y
```

```powershell
npx skills add leonxlnx/taste-skill --skill design-taste-frontend -a claude-code -y
```

```powershell
npx skills add pbakaus/impeccable --skill impeccable -a claude-code -y
```

```powershell
npx skills add cursor/plugins --skill unslop -a claude-code -y
```

```powershell
npx skills add nextlevelbuilder/ui-ux-pro-max-skill --skill ui-ux-pro-max -a claude-code -y
```

```powershell
npx skills add emilkowalski/skills --skill emil-design-eng -a claude-code -y
```

```powershell
npx skills add owl-listener/designer-skills --skill wireframe-spec -a claude-code -y
```

```powershell
npx skills add greensock/gsap-skills --skill gsap-core --skill gsap-scrolltrigger --skill gsap-timeline --skill gsap-performance -a claude-code -y
```

```powershell
npx skills add mengto/skills --skill cinematic-gsap-lenis-motion-system --skill scroll-scrubbed-visual-sequence --skill build-awwwards-quality-sites -a claude-code -y
```

```powershell
npx skills add astrolicious/agent-skills --skill astro -a claude-code -y
```

```powershell
npx skills add vercel-labs/agent-skills --skill web-design-guidelines -a claude-code -y
```

```powershell
npx skills add addyosmani/web-quality-skills --skill accessibility -a claude-code -y
```

> **Shortcut:** if you cloned this project, `skills-lock.json` is already there. Run `npx skills install` to restore every skill in one go.

> **Safety:** skills run with Claude's full permissions, so read a skill before trusting it. The CLI shows a security scan for each one. In this project, `design-taste-frontend` was rated "Critical" by one scanner because its scripts start a local headless Chrome and download icons and stock photos. We reviewed those scripts and found nothing that reads credentials or contacts hidden hosts. `astro` comes from a small repo (13 stars) but is plain instructions that point to the official Astro docs.

### ✅ Check

```powershell
npx skills list
```

Then **restart Claude Code** (or start a new session) and ask *"What skills do you have available?"*. All 18 should be listed.

---

## Step 6: Connectors (optional but powerful)

A **connector** (an MCP server) lets Claude operate another service directly, for example generating a video clip in Kling without you copying prompts back and forth.

- **Desktop app:** *Settings → Connectors* to browse and add.
- **Terminal:** `claude mcp add …` (each service's docs give the exact command), then `/mcp` to sign in.

Useful for this project:

| Connector | What Claude can do with it |
| --- | --- |
| **Your AI video tool** (Kling, RunPod, etc.), if it offers one | Generate and download clips from Claude |
| **GitHub** | Usually not needed, because the `gh` CLI from Step 2 already covers it |

> **No connector? No problem.** Claude writes the image and video prompts and you paste them into the tool's website. This is slower, but the result is the same.

### 6a. Setting up Kling (our AI video tool)

**1. Create the account.** Go to [kling.ai](https://kling.ai) and open the **Creative Studio** (`kling.ai/app`). Click **Sign in to Claim** (top right). New accounts get a free trial credit package. Sign up with Google or email.

**2. Pick a plan** at [kling.ai/app/membership/membership-plan](https://kling.ai/app/membership/membership-plan). Prices checked on 2026-12-01, monthly billing, during a 35%-off promotion:

| Plan | Price | Credits / month | Notes |
| --- | --- | --- | --- |
| Basic | Free | none monthly (trial credits on sign-up) | Watermarked, no commercial use |
| Standard | $6.50/mo for the first 3 months, then $8.80 | 660 | 1080p/4K, no watermark, commercial use |
| Pro | $24/mo for the first 3 months, then $32.56 | 3,000 | Adds priority access to new features |
| Premier | $135/mo for the first 3 months, then $181.99 | 18,000 | Early access to Dolby Vision video |
| Ultra+ | $402/mo for the first 3 months, then $544.99 | 57,000 | Studio volume |

For a website hero film (a handful of 5–10 s clips), **Standard** is the sensible start. Check the credit cost per clip in the generator before you commit. Prices and promos change often.

**3. Connect Kling to Claude Code** so Claude can generate clips directly:

```powershell
claude mcp add --transport http klingai https://kling.ai/mcp
```

Then in Claude Code type `/mcp`, pick **klingai**, choose **Authenticate**, and sign in with your Kling account in the browser window that opens.

### 6b. Alternatives to Kling

Pricing fetched from each official page on 2026-12-01 (monthly billing). Always re-check before buying.

| Service | Free tier | Cheapest paid plan | Good for |
| --- | --- | --- | --- |
| [Runway](https://runway.com/pricing) | 125 one-time credits | Standard $12/mo (625 credits, ~52 s of Gen-4.5) | Many models in one app (Gen-4.5, Kling, Seedance) |
| [Luma Dream Machine](https://lumalabs.ai/pricing) | Not listed on the pricing page | Plus $30/mo (10,000 credits, ~25 × 5 s 1080p clips) | Commercial use on its entry plan |
| [Pika](https://pika.art/pricing) | Credit packs only, no commercial licence | Starter $10/mo (600 credits) | Cheapest paid entry with a commercial licence |
| [Higgsfield](https://higgsfield.ai/pricing) | Selected models only | Starter $19/mo (270 credits) | Aggregator with some models unlimited on web |
| [Google Flow / Veo](https://one.google.com/about/google-ai-plans/) | Not stated | Comes with Google AI plans (Plus: 200 Flow credits/mo) | Good value if you already pay for Google AI |
| [Hailuo (MiniMax)](https://hailuoai.video) | Not confirmed | See site | Strong reference-image features |
| RunPod GPU (open models) | None | ~$1.39/hr GPU rental | Cheapest at volume, but technical to set up |

---

## Step 7: Creative pipeline (done in Phase 2 of the plan)

You don't need anything else installed for this. The flow is:

1. **Image generator:** keyframe stills, using prompts Claude writes from the art direction.
2. **Video generator:** image-to-video, 5–10 s cinematic clips.
3. **FFmpeg** (already installed): join the clips, then export them as numbered WebP frames.
4. **The website:** plays those frames on a `<canvas>` as you scroll.

---

## Finished setup checklist

- [ ] Accounts: Claude, GitHub, Vercel (linked to GitHub), image tool, video tool
- [ ] Installed: Node, Git, GitHub CLI, VS Code, FFmpeg, pnpm, Vercel CLI
- [ ] Logged in: `gh auth status` and `vercel whoami` both show your account
- [ ] Claude Code installed and signed in
- [ ] Design, motion and performance skills installed
- [ ] (Optional) Video tool connector added and signed in with `/mcp`
- [ ] Decisions made in [DESIGN.md](DESIGN.md#10-open-decisions)
