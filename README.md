# Secret Scanning with Gitleaks

**Catches hardcoded secrets before they ever reach Git history, using Gitleaks in CI and as a local pre-commit hook.**

Committing a secret is easy to do and hard to undo. Once something like an API key or access token lands in Git history, it stays there even if you delete it in a later commit, anyone who clones the repo can dig it out. This project sets up Gitleaks at two points: before a commit even happens, and again in CI as a backup if the first check gets skipped. It also walks through what actually happens when a secret slips through, including how to remove it from history for good.

## Setup

- Installed the Gitleaks binary and ran manual scans against the repo
- Added a GitHub Actions workflow so every push and pull request gets scanned automatically
- Installed the pre-commit framework and pointed a local hook directly at the Gitleaks binary, so commits get checked before they're finalized
- Wrote a custom `.gitleaks.toml` extending the default rules, with an allowlist for the `screenshots/` folder and README so those don't get flagged
- Ran a full scan across all branches and commit history, not just the current state

## The Demo

To test this, I committed a fake AWS credential on purpose.

1. First attempt: the pre-commit hook caught it immediately and blocked the commit before it entered history
2. Bypassed the hook with `--no-verify` to simulate someone skipping the local check
3. Pushed it, and GitHub Actions caught it in CI, failing the run and pointing to the exact file, line, and commit
4. Removed it permanently from Git history using `git filter-branch`, then force-pushed the cleaned history
5. Confirmed the original commit now returns a 404 on GitHub, since it no longer exists anywhere in the repo

### Screenshots

<img src="screenshots/pre-commit-hook-blocking-secret.png" width="600" alt="Pre-commit hook blocking secret"/>

<h3>Gitleaks blocking a commit containing a fake AWS key before it enters history.</h3>

<img src="screenshots/ci-catching-bypassed-secret.png" width="600" alt="CI catching bypassed secret"/>

<h3>GitHub Actions failing the same secret after it was pushed with --no-verify.</h3>

<img src="screenshots/clean-scan-result.png" width="600" alt="Clean scan result"/>

<h3>Full history scan across all branches showing no leaks found after remediation.</h3>

<img src="screenshots/proof-of-remediation-404-commit.png" width="600" alt="Proof of remediation"/>

<h3>The commit that held the fake secret returns a 404 after filter-branch rewrote history and the cleaned version was force-pushed.</h3>

## How to Use

1. Clone this repo
2. Download the Gitleaks binary for your OS from the [Gitleaks releases page](https://github.com/gitleaks/gitleaks/releases)
3. Run a manual scan: `gitleaks detect --source=. --config=.gitleaks.toml --verbose`
4. Install pre-commit with `pip install pre-commit`, then run `pre-commit install` to activate the hook
5. Try committing a file with a fake credential to see it get blocked
6. Push to GitHub to see the same secret caught in CI

## Tools Used

Gitleaks, GitHub Actions, pre-commit, Git, git filter-branch

## Files

- `.github/workflows/gitleaks.yml` - CI workflow scanning every push and pull request
- `.pre-commit-config.yaml` - local hook pointing at the Gitleaks binary
- `.gitleaks.toml` - custom rules and allowlist
- `.gitignore` - excludes the downloaded binary from version control

## Note

The original spec also includes integrating with GitHub Advanced Security for centralized alerts. That requires a GitHub Enterprise or Advanced Security license, which isn't available here, so it's left out.