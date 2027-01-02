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

## Recent practical updates

- **Secure a public repository:** With admin access, the `gh secure` CLI extension can set up branch protection, private vulnerability reporting, secret scanning, Dependabot, and CodeQL. Preview changes with `--dry-run`. [GitHub Blog](https://github.blog/security/secure-your-repository-in-two-minutes-gh-secure/)
- **Refresh your GitHub CLI sign-in:** Starting with version 2.108, new browser-based OAuth sign-ins use expiring tokens by default where supported. Existing credentials don't change, so run `gh auth logout`, then `gh auth login` to switch. [GitHub Changelog](https://github.blog/changelog/2026-12-16-github-cli-expiring-tokens-by-default-for-new-logins-ga/)
- **Check npm publishing tokens:** npm is targeting February 28, 2027 to end direct publishing with tokens that bypass 2FA. For direct publishing from CI, switch to trusted publishing. [GitHub Changelog](https://github.blog/changelog/2026-12-14-npm-ending-bypass-2fa-direct-publishing-feb-28-2027-whats-next-ga/)
- **Take Copilot customizations to the cloud:** Add a `.copilot` directory to your dotfiles repository and enable sync in Copilot cloud settings to use personal skills, agents, and instructions in cloud sessions. [GitHub Changelog](https://github.blog/changelog/2026-12-17-sync-your-copilot-customizations-to-the-cloud-with-dotfiles/)
