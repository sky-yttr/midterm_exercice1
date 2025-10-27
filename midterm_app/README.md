


This repository contains a minimal Node.js project. The goal is to demonstrate a GitHub Actions workflow that runs tests and a build on push to `main` and on pull requests targeting `main`.

We have
- `package.json`: with test/build scripts.
- `.github/workflows/ci.yml` — GitHub Actions workflow that installs dependencies, runs tests and build.



## How the GitHub Action works

- Workflow file: `.github/workflows/ci.yml`
- Triggers: `push` to `main`, and `pull_request` targeting `main`.
- Steps performed by the workflow:
	1. Checkout repository
	2. Setup Node.js
	3. Install dependencies
	4. Run `npm test`
	5. Run `npm run build` 
