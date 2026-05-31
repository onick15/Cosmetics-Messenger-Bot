# Cosmetics Messenger Bot

Facebook Messenger auto-reply sales assistant for a cosmetics and skincare
business in Bangladesh.

The project uses:

- n8n for workflow automation
- Meta Messenger Webhooks and Send API
- OpenRouter for text and vision-capable AI models
- Google Sheets for products, settings, FAQs, sessions, orders, handover cases,
  and message buffering
- Cash on Delivery order handling for Bangladesh

## Features

- Text, image, text-and-image, and multi-image Messenger input
- English, Bangla, Banglish, and mixed-language replies
- Product questions, FAQs, order collection, confirmation, and human handover
- Google Sheets-backed conversation memory and message buffering
- Product prefiltering to reduce AI input tokens
- Safe skincare image handling without medical diagnosis

## Public Workflow Template

Import this file into n8n:

```text
n8n_templates/Facebook_Messenger_Live_Workflow_TEMPLATE.json
```

The public template contains placeholders only. Configure credentials privately
inside your own n8n instance. Never commit API keys, Page access tokens, webhook
verify tokens, or private spreadsheet IDs to GitHub.

The local `n8n_finalworkflows/` directory is intentionally ignored because live
workflow exports may include sensitive values.

## Documentation

Project setup references are available in `docs/`.

For the required Google Sheets tabs and columns, start with:

```text
docs/GOOGLE_SHEETS_SCHEMA.md
```

## Privacy Policy

This repository includes a GitHub Pages privacy policy and data-deletion page
for the Meta app:

```text
docs/privacy-policy.html
docs/terms-of-service.html
docs/data-deletion.html
```

After publishing this repository as `Cosmetics-Messenger-Bot`, enable GitHub
Pages from the `main` branch and `/docs` folder.

The public URLs will be:

```text
https://onick15.github.io/Cosmetics-Messenger-Bot/privacy-policy.html
https://onick15.github.io/Cosmetics-Messenger-Bot/terms-of-service.html
https://onick15.github.io/Cosmetics-Messenger-Bot/data-deletion.html
```

## Security

Read `PUBLIC_UPLOAD_CHECKLIST.md` before publishing or committing workflow
exports.
