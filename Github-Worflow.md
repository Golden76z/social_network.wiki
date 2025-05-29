# 🚀 GitHub Workflow

## 🔀 Branch Structure

### `main`
- Represents the production-ready codebase.
- All releases are tagged from this branch.
- Only stable code is merged here (via release or hotfix).

### `dev`
- The active development branch.
- All features are integrated here before a release.
- Periodically merged into `main` for releases.

### `feature/*`
- Short-lived branches created from `dev`.
- Used for individual features, tasks, or improvements.
- Merged back into `dev` when completed.

### `hotfix/*`
- Created from `main` to fix critical issues in production.
- Merged back into `main` and optionally into `dev` if needed.

---

## 🔁 Workflow Overview

- `main` → branch → `dev`
- `dev` → branch → `feature/*`
- `feature/*` → merge → `dev`
- `dev` → merge → `main`
- `main` → branch → `hotfix/*`
- `hotfix/*` → merge → `main`
- `hotfix/*` → optionally merge → `dev`

---

![Github Workflow](images/github_workflow.png)

---

## 📄 Step-by-Step Workflow

### 🧪 1. Develop a New Feature

1. Branch off from `dev`:

    ```bash
    git checkout dev
    git pull
    // Creating a new branch and switching to it
    git checkout -b feature/your-feature-name
    ```

2. Implement and commit your changes.

3. When ready, open a **pull request (PR)** to merge into `dev`.

---

### 🚀 2. Create a Release

1. When `dev` is stable and ready:

    ```bash
    git checkout main
    git pull
    git merge dev
    // Always name the releases accordingly (1.0 being the social-network without optionals)
    git tag -a vX.X.X -m "Release vX.X.X"
    git push --follow-tags
    ```

2. Document the release in the **Releases** section.

---

### 🛠️ 3. Hotfix a Production Bug

1. Branch off from `main`:

    ```bash
    git checkout main
    git pull
    git checkout -b hotfix/bug-description
    ```

2. Fix the issue and commit.

3. Merge back into `main`:

    ```bash
    git checkout main
    git merge hotfix/bug-description
    git push
    ```

4. Optionally merge into `dev`:

    ```bash
    git checkout dev
    git merge hotfix/bug-description
    git push
    ```

---

## 🔒 Best Practices

- Keep `main` always production-ready.
- Regularly sync `dev` with `main` if hotfixes occur.
- Use descriptive branch names:
  - `feature/login-form`, `feature/add-payment`
  - `hotfix/null-pointer`, `hotfix/login-redirect`
- Write clear PR titles and descriptions.
- Prefer smaller, focused PRs for easier review.

---
