<html><head></head><body><h1>Gitflow Strategy</h1>
<blockquote>
<p><strong>TL;DR</strong> — We use a <strong>hybrid train-release model</strong> with an automated Playwright QA gate. No un-QA'd feature can reach a release branch by design, not by discipline.</p>
</blockquote>
<hr>
<h2>Table of Contents</h2>
<ul>
<li><a href="https://claude.ai/chat/6790066a-4f29-44e2-84e6-9f91e5717a2c#branch-overview">Branch Overview</a></li>
<li><a href="https://claude.ai/chat/6790066a-4f29-44e2-84e6-9f91e5717a2c#branch-naming-conventions">Branch Naming Conventions</a></li>
<li><a href="https://claude.ai/chat/6790066a-4f29-44e2-84e6-9f91e5717a2c#the-flow-step-by-step">The Flow Step by Step</a></li>
<li><a href="https://claude.ai/chat/6790066a-4f29-44e2-84e6-9f91e5717a2c#the-qa-gate--playwright-sidecar">The QA Gate — Playwright Sidecar</a></li>
<li><a href="https://claude.ai/chat/6790066a-4f29-44e2-84e6-9f91e5717a2c#release-process">Release Process</a></li>
<li><a href="https://claude.ai/chat/6790066a-4f29-44e2-84e6-9f91e5717a2c#hotfix-process">Hotfix Process</a></li>
<li><a href="https://claude.ai/chat/6790066a-4f29-44e2-84e6-9f91e5717a2c#rules-of-the-road">Rules of the Road</a></li>
<li><a href="https://claude.ai/chat/6790066a-4f29-44e2-84e6-9f91e5717a2c#faq">FAQ</a></li>
</ul>
<hr>
<h2>Branch Overview</h2>

Branch | Purpose | Who merges into it | Protected
-- | -- | -- | --
main | Production. Always deployable. Tagged on every release. | release/vX.X only | ✅ Yes
staging | QA gate. Only QA-green features live here. | develop via PR + Playwright pass | ✅ Yes
develop | Integration. Features land here first. Can be noisy. | feature/* via PR | ✅ Yes
release/vX.X | Release candidate. Cut from staging. | staging only | ✅ Yes
feature/* | Individual feature work. | Developer | ❌ No
hotfix/* | Emergency production fix. | Developer | ❌ No


<h3>Agentic layer (future)</h3>
<p>The Playwright agent layer can:</p>
<ul>
<li>Auto-explore new UI surfaces introduced in a PR</li>
<li>Generate test cases based on diff analysis</li>
<li>Post a natural language QA summary as a PR comment</li>
</ul>
<p>Until the agent layer is wired up, contributors are expected to ship smoke tests with every feature PR. See <a href="https://claude.ai/chat/CONTRIBUTING.md">CONTRIBUTING.md</a>.</p>
<h3>LiveView compatibility</h3>
<p>Playwright handles Phoenix LiveView well out of the box:</p>
<ul>
<li>WebSocket connections are tracked natively</li>
<li><code>waitForSelector</code> and <code>waitForResponse</code> work with LiveView's DOM patching</li>
<li>No special configuration needed for most LiveView interactions</li>
</ul>
<hr>
<h2>Release Process</h2>
<ol>
<li><strong>QA sign-off</strong> — confirm <code>staging</code> Playwright regression suite is green</li>
<li><strong>Cut the release branch</strong>
<pre><code class="language-bash">git checkout staginggit pull origin staginggit checkout -b release/v1.4git push origin release/v1.4
</code></pre></li>
<li><strong>Bump the version</strong> — update <code>mix.exs</code> and <code>CHANGELOG.md</code> on the release branch</li>
<li><strong>Final smoke test</strong> — run Playwright against the release branch preview</li>
<li><strong>Merge to <code>main</code></strong>
<pre><code class="language-bash">git checkout maingit merge --no-ff release/v1.4git tag -a v1.4.0 -m "Release v1.4.0"git push origin main --tags
</code></pre></li>
<li><strong>Back-merge to <code>develop</code></strong>
<pre><code class="language-bash">git checkout developgit merge --no-ff release/v1.4git push origin develop
</code></pre></li>
<li><strong>Delete the release branch</strong> once merged</li>
</ol>
<hr>
<h2>Hotfix Process</h2>
<p>Hotfixes bypass <code>develop</code> and <code>staging</code> — they go straight from <code>main</code> to production.</p>
<pre><code>main ──► hotfix/APP-99-fix-crash
              │
              │  Minimal targeted Playwright smoke test
              │
              ▼
           main (merged + tagged)
              │
              ▼
           develop (back-merged)
</code></pre>
<pre><code class="language-bash"># Start the hotfix
git checkout main
git checkout -b hotfix/APP-99-fix-login-crash

# ... make the fix ...

# Merge back to main
git checkout main
git merge --no-ff hotfix/APP-99-fix-login-crash
git tag -a v1.3.1 -m "Hotfix v1.3.1"
git push origin main --tags

# Back-merge to develop
git checkout develop
git merge --no-ff hotfix/APP-99-fix-login-crash
git push origin develop
</code></pre>
<blockquote>
<p>⚠️ Hotfixes must include a targeted Playwright smoke test covering the fixed behaviour. No exceptions.</p>
</blockquote>
<hr>
<h2>Rules of the Road</h2>
<ul>
<li><strong>Never force-push</strong> to <code>main</code>, <code>staging</code>, or <code>develop</code></li>
<li><strong>Never merge</strong> a feature directly into <code>staging</code> or <code>main</code> — always go through <code>develop</code> first</li>
<li><strong>Never cut a release</strong> from <code>develop</code> — always from <code>staging</code></li>
<li><strong>All PRs require</strong> at least one reviewer approval + green Playwright CI</li>
<li><strong>Feature branches are short-lived</strong> — aim to merge within 2–3 days to avoid drift</li>
<li><strong>Rebase feature branches</strong> on <code>develop</code> before opening a PR to reduce merge conflicts</li>
<li><strong>Write smoke tests</strong> with your feature — un-tested features block the whole pipeline</li>
</ul>
<hr>
<h2>FAQ</h2>
<p><strong>Q: A feature passed smoke tests but broke something on staging regression. What now?</strong></p>
<p>Revert the merge of that feature from <code>develop</code> and re-open it as a new PR once fixed. Do not try to patch it directly on <code>staging</code>.</p>
<hr>
<p><strong>Q: Two features conflict at the Playwright regression stage. Which one gets reverted?</strong></p>
<p>The one that was merged to <code>develop</code> later. First-in has priority. The second feature author is responsible for resolving the conflict and re-running CI.</p>
<hr>
<p><strong>Q: Can we cherry-pick a single feature from <code>develop</code> to <code>staging</code>?</strong></p>
<p>Only as a last resort. Cherry-picks are allowed but must be explicitly approved by a maintainer and re-run the full regression suite after the pick.</p>
<hr>
<p><strong>Q: Who owns the Playwright test baseline?</strong></p>
<p>Contributors own smoke tests for their feature. The core team owns regression tests. When a new feature introduces UI surfaces not covered by existing regression tests, the contributor is expected to add regression coverage or open a follow-up issue tagged <code>test-coverage</code>.</p>
<hr>
<p><strong>Q: What's the difference between <code>staging</code> and a release branch?</strong></p>
<p><code>staging</code> is a living branch — features are continuously promoted to it. A <code>release/vX.X</code> branch is a snapshot cut from <code>staging</code> at a specific point in time, then locked for version bumping and final testing only. Nothing new lands on a release branch after it's cut.</p></body></html># Gitflow Strategy

> **TL;DR** — We use a **hybrid train-release model** with an automated Playwright QA gate. No un-QA'd feature can reach a release branch by design, not by discipline.

---

## Table of Contents

- [[Branch Overview](https://claude.ai/chat/6790066a-4f29-44e2-84e6-9f91e5717a2c#branch-overview)](#branch-overview)
- [[Branch Naming Conventions](https://claude.ai/chat/6790066a-4f29-44e2-84e6-9f91e5717a2c#branch-naming-conventions)](#branch-naming-conventions)
- [[The Flow Step by Step](https://claude.ai/chat/6790066a-4f29-44e2-84e6-9f91e5717a2c#the-flow-step-by-step)](#the-flow-step-by-step)
- [[The QA Gate — Playwright Sidecar](https://claude.ai/chat/6790066a-4f29-44e2-84e6-9f91e5717a2c#the-qa-gate--playwright-sidecar)](#the-qa-gate--playwright-sidecar)
- [[Release Process](https://claude.ai/chat/6790066a-4f29-44e2-84e6-9f91e5717a2c#release-process)](#release-process)
- [[Hotfix Process](https://claude.ai/chat/6790066a-4f29-44e2-84e6-9f91e5717a2c#hotfix-process)](#hotfix-process)
- [[Rules of the Road](https://claude.ai/chat/6790066a-4f29-44e2-84e6-9f91e5717a2c#rules-of-the-road)](#rules-of-the-road)
- [[FAQ](https://claude.ai/chat/6790066a-4f29-44e2-84e6-9f91e5717a2c#faq)](#faq)

---

## Branch Overview

| Branch | Purpose | Who merges into it | Protected |
|---|---|---|---|
| `main` | Production. Always deployable. Tagged on every release. | `release/vX.X` only | ✅ Yes |
| `staging` | QA gate. Only QA-green features live here. | `develop` via PR + Playwright pass | ✅ Yes |
| `develop` | Integration. Features land here first. Can be noisy. | `feature/*` via PR | ✅ Yes |
| `release/vX.X` | Release candidate. Cut from `staging`. | `staging` only | ✅ Yes |
| `feature/*` | Individual feature work. | Developer | ❌ No |
| `hotfix/*` | Emergency production fix. | Developer | ❌ No |

---

## Branch Naming Conventions

```
feature/<ticket-id>-short-description     # e.g. feature/APP-42-user-auth
hotfix/<ticket-id>-short-description      # e.g. hotfix/APP-99-fix-login-crash
release/vMAJOR.MINOR                      # e.g. release/v1.4
```

- Use **kebab-case** only
- Always prefix with a ticket/issue ID when one exists
- Keep descriptions short — 3–5 words max

---

## The Flow Step by Step

```
feature/*
    │
    │  PR opened → Playwright runs on
    │  isolated preview environment
    │
    ▼
  develop  ◄── features merge here only after Playwright passes
    │
    │  PR to staging → full regression suite runs
    │
    ▼
  staging  ◄── only QA-green code lives here
    │
    │  Release cut from staging
    │
    ▼
 release/vX.X
    │
    ▼
   main  ◄── tagged, production deployed
```

### Key principle

> **`develop` is the junk drawer. `staging` is the gate. `main` is sacred.**

A feature that hasn't passed Playwright never touches `staging`. A release is always cut from `staging`, so by construction every release contains only QA-green code.

---

## The QA Gate — Playwright Sidecar

We run Playwright as a **sidecar** — a separate Node.js project under `/e2e` in the repo root, targeting the running Phoenix/Elixir app over HTTP.

### Repo structure

```
/
├── lib/              ← Elixir / Phoenix app
├── priv/
├── config/
├── e2e/              ← Playwright sidecar
│   ├── tests/
│   │   ├── smoke/    ← runs on every feature PR
│   │   └── regression/ ← runs on staging PRs
│   ├── playwright.config.ts
│   └── package.json
├── .github/
│   └── workflows/
│       ├── feature-qa.yml   ← triggers on feature/* PR
│       └── staging-qa.yml   ← triggers on staging PR
└── mix.exs
```

### Two test layers

| Layer | Runs when | Scope |
|---|---|---|
| **Smoke** | PR opened against `develop` | Feature-specific tests + core happy paths |
| **Regression** | PR opened against `staging` | Full suite — all features, all flows |

### Agentic layer (future)

The Playwright agent layer can:
- Auto-explore new UI surfaces introduced in a PR
- Generate test cases based on diff analysis
- Post a natural language QA summary as a PR comment

Until the agent layer is wired up, contributors are expected to ship smoke tests with every feature PR. See [[CONTRIBUTING.md](https://claude.ai/chat/CONTRIBUTING.md)](CONTRIBUTING.md).

### LiveView compatibility

Playwright handles Phoenix LiveView well out of the box:
- WebSocket connections are tracked natively
- `waitForSelector` and `waitForResponse` work with LiveView's DOM patching
- No special configuration needed for most LiveView interactions

---

## Release Process

1. **QA sign-off** — confirm `staging` Playwright regression suite is green
2. **Cut the release branch**
   ```bash
   git checkout staging
   git pull origin staging
   git checkout -b release/v1.4
   git push origin release/v1.4
   ```
3. **Bump the version** — update `mix.exs` and `CHANGELOG.md` on the release branch
4. **Final smoke test** — run Playwright against the release branch preview
5. **Merge to `main`**
   ```bash
   git checkout main
   git merge --no-ff release/v1.4
   git tag -a v1.4.0 -m "Release v1.4.0"
   git push origin main --tags
   ```
6. **Back-merge to `develop`**
   ```bash
   git checkout develop
   git merge --no-ff release/v1.4
   git push origin develop
   ```
7. **Delete the release branch** once merged

---

## Hotfix Process

Hotfixes bypass `develop` and `staging` — they go straight from `main` to production.

```
main ──► hotfix/APP-99-fix-crash
              │
              │  Minimal targeted Playwright smoke test
              │
              ▼
           main (merged + tagged)
              │
              ▼
           develop (back-merged)
```

```bash
# Start the hotfix
git checkout main
git checkout -b hotfix/APP-99-fix-login-crash

# ... make the fix ...

# Merge back to main
git checkout main
git merge --no-ff hotfix/APP-99-fix-login-crash
git tag -a v1.3.1 -m "Hotfix v1.3.1"
git push origin main --tags

# Back-merge to develop
git checkout develop
git merge --no-ff hotfix/APP-99-fix-login-crash
git push origin develop
```

> ⚠️ Hotfixes must include a targeted Playwright smoke test covering the fixed behaviour. No exceptions.

---

## Rules of the Road

- **Never force-push** to `main`, `staging`, or `develop`
- **Never merge** a feature directly into `staging` or `main` — always go through `develop` first
- **Never cut a release** from `develop` — always from `staging`
- **All PRs require** at least one reviewer approval + green Playwright CI
- **Feature branches are short-lived** — aim to merge within 2–3 days to avoid drift
- **Rebase feature branches** on `develop` before opening a PR to reduce merge conflicts
- **Write smoke tests** with your feature — un-tested features block the whole pipeline

---

## FAQ

**Q: A feature passed smoke tests but broke something on staging regression. What now?**

Revert the merge of that feature from `develop` and re-open it as a new PR once fixed. Do not try to patch it directly on `staging`.

---

**Q: Two features conflict at the Playwright regression stage. Which one gets reverted?**

The one that was merged to `develop` later. First-in has priority. The second feature author is responsible for resolving the conflict and re-running CI.

---

**Q: Can we cherry-pick a single feature from `develop` to `staging`?**

Only as a last resort. Cherry-picks are allowed but must be explicitly approved by a maintainer and re-run the full regression suite after the pick.

---

**Q: Who owns the Playwright test baseline?**

Contributors own smoke tests for their feature. The core team owns regression tests. When a new feature introduces UI surfaces not covered by existing regression tests, the contributor is expected to add regression coverage or open a follow-up issue tagged `test-coverage`.

---

**Q: What's the difference between `staging` and a release branch?**

`staging` is a living branch — features are continuously promoted to it. A `release/vX.X` branch is a snapshot cut from `staging` at a specific point in time, then locked for version bumping and final testing only. Nothing new lands on a release branch after it's cut.