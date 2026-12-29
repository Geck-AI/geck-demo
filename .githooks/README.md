# Commit and push checks

- `pre-commit` stops a commit that contains a key or password.
- `pre-push` stops a direct push to a working branch (main, master, dev, staging, production, upsc). Use a pull request.

1. Install the tool. Mac: `brew install gitleaks trivy`. Windows: `winget install gitleaks`.
2. Turn the checks on, once per copy of this repo:

       git config core.hooksPath .githooks

   In Node projects, `npm install` does this for you.

The security checks also run on GitHub for every pull request (`.github/workflows/security.yml`).
They only report for now. They start to block when the repo variable `SECURITY_ENFORCE` is `true`.
