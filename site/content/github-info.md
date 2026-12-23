# GitHub Info

## Mona's editorial angle

Mona's website focuses on practical GitHub guidance backed by official references from:

- docs.github.com
- github.blog
- github.blog/changelog

## Current homepage themes

- GitHub collaboration basics: repositories, branches, pull requests, and merges.
- GitHub Copilot as an AI coding assistant across the IDE, CLI, and GitHub.
- GitHub Actions as the automation layer behind repository workflows.
- Recent GitHub Blog and Changelog stories worth watching.

## Recent updates worth trying

- **Start with a small Copilot skill:** Put task instructions in a `SKILL.md` file, then share and improve it with teammates through pull requests. ([GitHub Blog](https://github.blog/ai-and-ml/github-copilot/these-are-the-copilot-skills-github-employees-use-every-day/))
- **Check your repository's security basics:** The `gh secure` CLI extension can set up core protections on public repositories you administer. Preview changes with `--dry-run` first. ([GitHub Blog](https://github.blog/security/secure-your-repository-in-two-minutes-gh-secure/))
- **Refresh your GitHub CLI sign-in:** GitHub CLI 2.108 and later requests expiring tokens for new browser-based sign-ins. Existing credentials don't change until you sign in again; older GitHub Enterprise Server versions fall back to non-expiring tokens. ([GitHub Changelog](https://github.blog/changelog/2026-12-16-github-cli-expiring-tokens-by-default-for-new-logins-ga/))
- **Review npm publishing workflows:** npm is targeting February 28, 2027, to end direct publishing with tokens that bypass 2FA. To keep publishing directly from CI, switch to trusted publishing. ([GitHub Changelog](https://github.blog/changelog/2026-12-14-npm-ending-bypass-2fa-direct-publishing-feb-28-2027-whats-next-ga/))
