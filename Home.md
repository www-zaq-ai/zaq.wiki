<html><head></head><body><h1>Git Flow</h1>
<h2>Overview</h2>
<p>This project follows a simple trunk-based Git flow designed to keep things straightforward for contributors of all levels.</p>
<hr>
<h2>Branch Strategy</h2>

Branch | Purpose
-- | --
main | Source of truth. Always stable and deployable.
feature/* | New features and non-urgent bug fixes.
hotfix/* | Urgent patches after a release has been tagged.


<h3>Examples</h3>
<pre><code>feat: add user authentication
fix: resolve crash on empty input
chore: update dependencies
docs: add setup instructions to README
feat!: redesign public API (breaking change)
</code></pre>
<hr>
<h2>Branch Protection</h2>
<ul>
<li>Direct pushes to <code>main</code> are <strong>not allowed</strong>.</li>
<li>All changes must go through a Pull Request.</li>
<li>All CI checks must pass before merging.</li>
</ul></body></html># Git Flow

## Overview

This project follows a simple trunk-based Git flow designed to keep things straightforward for contributors of all levels.

---

## Branch Strategy

| Branch | Purpose |
|---|---|
| `main` | Source of truth. Always stable and deployable. |
| `feature/*` | New features and non-urgent bug fixes. |
| `hotfix/*` | Urgent patches after a release has been tagged. |

---

## Flow Diagram

```
feature/*  ──┐
             ├──► main ──► [release-please PR] ──► tag (vX.Y.Z)
hotfix/*   ──┘
```

---

## Feature Development

1. Cut a branch from `main`:
   ```bash
   git checkout main
   git pull origin main
   git checkout -b feature/your-feature-name
   ```

2. Make your changes and commit using [[Conventional Commits](https://claude.ai/chat/76e5bc0b-72d7-4b87-89bf-1483960e9372#commit-convention)](#commit-convention).

3. Push and open a Pull Request targeting `main`:
   ```bash
   git push origin feature/your-feature-name
   ```

4. GitHub Actions will run automatically on your branch (tests, linting, etc.).

5. Once approved and all checks pass, merge into `main`.

---

## Hotfix

Used when a critical bug is found **after a release has been tagged** and cannot wait for the next feature cycle.

1. Cut a branch from `main`:
   ```bash
   git checkout main
   git pull origin main
   git checkout -b hotfix/your-fix-name
   ```

2. Apply the fix and commit using `fix:` prefix (see [[Conventional Commits](https://claude.ai/chat/76e5bc0b-72d7-4b87-89bf-1483960e9372#commit-convention)](#commit-convention)).

3. Push and open a Pull Request targeting `main`:
   ```bash
   git push origin hotfix/your-fix-name
   ```

4. Once merged, `release-please` will bump a **patch version** (e.g. `v1.2.0` → `v1.2.1`).

---

## Release Process

Releases are fully automated via [`[release-please](https://github.com/googleapis/release-please)`](https://github.com/googleapis/release-please).

- After merging into `main`, `release-please` opens or updates a **Release PR** automatically.
- The Release PR collects all changes and bumps the version based on commit types.
- Merging the Release PR creates a **tag** and a **GitHub Release** with a changelog.

> You do not need to manually create tags or write changelogs.

---

## Commit Convention

This project follows [[Conventional Commits](https://www.conventionalcommits.org/)](https://www.conventionalcommits.org/). This is **required** as `release-please` relies on it to generate changelogs and determine version bumps.

| Prefix | When to use | Version bump |
|---|---|---|
| `feat:` | A new feature | Minor (`v1.1.0` → `v1.2.0`) |
| `fix:` | A bug fix | Patch (`v1.1.0` → `v1.1.1`) |
| `chore:` | Maintenance, deps, config | None |
| `docs:` | Documentation only | None |
| `refactor:` | Code change, no feature or fix | None |
| `test:` | Adding or updating tests | None |
| `BREAKING CHANGE:` | Introduces a breaking API change | Major (`v1.0.0` → `v2.0.0`) |

### Examples

```
feat: add user authentication
fix: resolve crash on empty input
chore: update dependencies
docs: add setup instructions to README
feat!: redesign public API (breaking change)
```

---

## Branch Protection

- Direct pushes to `main` are **not allowed**.
- All changes must go through a Pull Request.
- All CI checks must pass before merging.<html><head></head><body><h1>Git Flow</h1>
<h2>Overview</h2>
<p>This project follows a simple trunk-based Git flow designed to keep things straightforward for contributors of all levels.</p>
<hr>
<h2>Branch Strategy</h2>

Branch | Purpose
-- | --
main | Source of truth. Always stable and deployable.
feature/* | New features and non-urgent bug fixes.
hotfix/* | Urgent patches after a release has been tagged.


<h3>Examples</h3>
<pre><code>feat: add user authentication
fix: resolve crash on empty input
chore: update dependencies
docs: add setup instructions to README
feat!: redesign public API (breaking change)
</code></pre>
<hr>
<h2>Branch Protection</h2>
<ul>
<li>Direct pushes to <code>main</code> are <strong>not allowed</strong>.</li>
<li>All changes must go through a Pull Request.</li>
<li>All CI checks must pass before merging.</li>
</ul></body></html># Git Flow

## Overview

This project follows a simple trunk-based Git flow designed to keep things straightforward for contributors of all levels.

---

## Branch Strategy

| Branch | Purpose |
|---|---|
| `main` | Source of truth. Always stable and deployable. |
| `feature/*` | New features and non-urgent bug fixes. |
| `hotfix/*` | Urgent patches after a release has been tagged. |

---

## Flow Diagram

```
feature/*  ──┐
             ├──► main ──► [release-please PR] ──► tag (vX.Y.Z)
hotfix/*   ──┘
```

---

## Feature Development

1. Cut a branch from `main`:
   ```bash
   git checkout main
   git pull origin main
   git checkout -b feature/your-feature-name
   ```

2. Make your changes and commit using [[Conventional Commits](https://claude.ai/chat/76e5bc0b-72d7-4b87-89bf-1483960e9372#commit-convention)](#commit-convention).

3. Push and open a Pull Request targeting `main`:
   ```bash
   git push origin feature/your-feature-name
   ```

4. GitHub Actions will run automatically on your branch (tests, linting, etc.).

5. Once approved and all checks pass, merge into `main`.

---

## Hotfix

Used when a critical bug is found **after a release has been tagged** and cannot wait for the next feature cycle.

1. Cut a branch from `main`:
   ```bash
   git checkout main
   git pull origin main
   git checkout -b hotfix/your-fix-name
   ```

2. Apply the fix and commit using `fix:` prefix (see [[Conventional Commits](https://claude.ai/chat/76e5bc0b-72d7-4b87-89bf-1483960e9372#commit-convention)](#commit-convention)).

3. Push and open a Pull Request targeting `main`:
   ```bash
   git push origin hotfix/your-fix-name
   ```

4. Once merged, `release-please` will bump a **patch version** (e.g. `v1.2.0` → `v1.2.1`).

---

## Release Process

Releases are fully automated via [`[release-please](https://github.com/googleapis/release-please)`](https://github.com/googleapis/release-please).

- After merging into `main`, `release-please` opens or updates a **Release PR** automatically.
- The Release PR collects all changes and bumps the version based on commit types.
- Merging the Release PR creates a **tag** and a **GitHub Release** with a changelog.

> You do not need to manually create tags or write changelogs.

---

## Commit Convention

This project follows [[Conventional Commits](https://www.conventionalcommits.org/)](https://www.conventionalcommits.org/). This is **required** as `release-please` relies on it to generate changelogs and determine version bumps.

| Prefix | When to use | Version bump |
|---|---|---|
| `feat:` | A new feature | Minor (`v1.1.0` → `v1.2.0`) |
| `fix:` | A bug fix | Patch (`v1.1.0` → `v1.1.1`) |
| `chore:` | Maintenance, deps, config | None |
| `docs:` | Documentation only | None |
| `refactor:` | Code change, no feature or fix | None |
| `test:` | Adding or updating tests | None |
| `BREAKING CHANGE:` | Introduces a breaking API change | Major (`v1.0.0` → `v2.0.0`) |

### Examples

```
feat: add user authentication
fix: resolve crash on empty input
chore: update dependencies
docs: add setup instructions to README
feat!: redesign public API (breaking change)
```

---

## Branch Protection

- Direct pushes to `main` are **not allowed**.
- All changes must go through a Pull Request.
- All CI checks must pass before merging.