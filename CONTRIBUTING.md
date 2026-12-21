# Contributing to CampKart

First off, thank you for considering contributing to CampKart! This project is built for the Init Club, and community contributions are what make it great.

## 🌿 Branching Strategy

We follow a strict branching model to keep our codebase stable:
* **`main`**: Production-ready code only. Do not push directly to this branch.
* **Feature Branches**: Always create a new branch from `main` for your work. 
  * Use the format: `feat/short-description` (e.g., `feat/add-login-button`)
  * Use the format: `fix/short-description` (e.g., `fix/header-styling`)

## 💻 Local Development

1. Fork the repository and clone it to your local machine.
2. Run `npm install` to install all dependencies.
3. Ask a core maintainer for the development environment variables and place them in a `.env.local` file.
4. Run `npm run dev` to start the local server.

## 📝 Commit Conventions

We use [Conventional Commits](https://www.conventionalcommits.org/). This means your commit messages should follow this structure:
* `feat: added user profile page`
* `fix: resolved dark mode text bug`
* `docs: updated README setup instructions`
* `style: formatted UI components`

## 🚀 Pull Request Process

1. Ensure your code is fully tested locally.
2. Run `npm run lint` and `npm run build` to catch any errors before pushing.
3. Open a Pull Request against the `main` branch.
4. Fill out the provided Pull Request Template completely.
5. Wait for a code review from a core maintainer. Once approved, it will be merged!