# Security Notes

Do not commit GitHub passwords, personal access tokens, API keys, cookies, or browser session exports.

GitHub no longer supports password-based Git operations for normal repository automation. Use one of:

- GitHub CLI after `gh auth login`
- A fine-scoped personal access token stored in a local credential manager
- SSH keys added to the GitHub account

This repository intentionally contains no credentials.

