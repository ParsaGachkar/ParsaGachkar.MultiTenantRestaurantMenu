# Contributing Guide

Thank you for considering contributing to ParsaGachkar.MultiTenantRestaurantMenu! We welcome contributions of all kinds—bug reports, documentation, or new features.

## ✨ How to Contribute

1. **Fork** the repository and create a new branch (`git checkout -b feature/amazing-feature`).
2. **Commit** your changes frequently. Please use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) for all commit messages.
3. **Push** to the branch and open a Pull Request (PR).

## 📜 Commit Messages (Mandatory)

We follow the Conventional Commits standard. This makes it easy for us to manage versioning, determine which part of the codebase was changed, and automatically generate changelogs.

Format: `<type>(<scope>): <description>`

**Types:**
*   `feat`: A new feature. (e.g., `feat(auth): add username validation`)
*   `fix`: A bug fix.
*   `docs`: Changes to documentation only.
*   `style`: Code style changes (formatting, semi-colons, etc.).
*   `refactor`: A code change that neither fixes a bug nor adds a feature.
*   `perf`: A performance improvement.

**Scope (Optional):**
The scope is a portion of the codebase affected by the commit (e.g., `auth`, `api`, `ui`).

## 🚀 Next Steps

## 🌳 Branching Strategy (Git Flow)

We use a modified Git Flow pattern to manage our releases and features:

*   **`main`:** This branch tracks stable, production-ready code. Only hotfixes or fully released versions should be merged here.
*   **`develop`:** This branch is the primary integration branch for ongoing development. All new feature branches should eventually merge into `develop`.
*   **Feature Branches:** Always create a feature branch from `develop`. Name it descriptively (e.g., `feature/user-profile`).
    `git checkout develop`
    `git pull origin develop`
    `git checkout -b feature/my-new-thing`
*   **Hotfix/Release Branches:** For urgent fixes or pending releases, dedicated branches should be used following standard Git Flow procedures.

Remember to always sync your local `develop` branch from the remote: `git checkout develop && git pull origin develop`.

Please run your tests and ensure all provided examples work before submitting your changes!