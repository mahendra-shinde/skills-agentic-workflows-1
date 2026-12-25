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

## Practical updates (December 2026)

- **Build a Copilot skill:** a `SKILL.md` file tells Copilot when and how to do a repeatable task, and teams can review changes to it in pull requests. ([GitHub Blog](https://github.blog/ai-and-ml/github-copilot/these-are-the-copilot-skills-github-employees-use-every-day/))
- **Take personal Copilot settings to the cloud:** sync skills, custom agents, and instructions from a `.copilot` directory in your dotfiles repository. ([GitHub Changelog](https://github.blog/changelog/2026-12-17-sync-your-copilot-customizations-to-the-cloud-with-dotfiles/))
- **Secure a public repository:** with admin access, preview the `gh secure` extension's security settings using `--dry-run` before applying them. ([GitHub Blog](https://github.blog/security/secure-your-repository-in-two-minutes-gh-secure/))
- **Check Actions logs for secrets:** secret scanning can now alert on supported secrets in workflow logs. Rotate any exposed credential. ([GitHub Changelog](https://github.blog/changelog/2026-12-08-secret-scanning-alerts-for-github-actions-workflow-logs/))
- **Refresh your GitHub CLI sign-in:** from version 2.108, new browser sign-ins use expiring tokens by default. Existing sign-ins don't change until you run `gh auth logout` and `gh auth login`. ([GitHub Changelog](https://github.blog/changelog/2026-12-16-github-cli-expiring-tokens-by-default-for-new-logins-ga/))
