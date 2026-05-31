# Public Upload Checklist

Use this checklist before publishing the repository or committing future
changes.

## Files That Must Stay Local

The `.gitignore` file excludes:

```text
n8n_finalworkflows/
PROJECT_HANDOFF.md
CODEX_MASTER_PROMPT.md
.env
.env.*
```

Do not force-add ignored files with GitHub Desktop or Git commands.

## Workflow Exports

Publish only sanitized workflow templates under:

```text
n8n_templates/
```

Before committing a template, confirm that it contains placeholders rather than
real values:

```text
PASTE_SPREADSHEET_ID_HERE
PASTE_OPENROUTER_API_KEY_HERE
PASTE_FACEBOOK_PAGE_ACCESS_TOKEN_HERE
PASTE_OPENROUTER_TEXT_MODEL_ID_HERE
PASTE_OPENROUTER_VISION_MODEL_ID_HERE
```

## GitHub Pages Setup

After publishing the repository with GitHub Desktop:

1. Open the repository on GitHub.
2. Open `Settings`.
3. Open `Pages`.
4. Under `Build and deployment`, select `Deploy from a branch`.
5. Select branch `main`.
6. Select folder `/docs`.
7. Save and wait for the deployment to finish.

Use these Meta app URLs:

```text
Privacy Policy URL:
https://onick15.github.io/Cosmetics-Messenger-Bot/privacy-policy.html

Terms of Service URL:
https://onick15.github.io/Cosmetics-Messenger-Bot/terms-of-service.html

Data Deletion Instructions URL:
https://onick15.github.io/Cosmetics-Messenger-Bot/data-deletion.html
```

## If A Secret Is Published

Deleting the file from the latest commit is not enough because Git history may
still contain it. Revoke and rotate the exposed credential immediately, then
remove it from Git history before publishing again.
