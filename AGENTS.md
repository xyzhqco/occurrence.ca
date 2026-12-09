# Agent notes

Occurrence: Squarespace site for occurrence.ca. This repo tracks the customizations that can live outside the CMS (see [README.md](README.md)). Tasks live in GitHub Issues.

## Hard rules

- Nothing here deploys. `custom.css` is pasted into Squarespace (Design, Custom CSS) by a person; never claim a change is live until it has been pasted and checked on occurrence.ca.
- Never change production, DNS (Cloudflare), Squarespace, Weglot or billing settings without Adam's explicit go-ahead.
- Secrets only through `.env` and the client's own secret store. Never commit them.
- Missing facts are flagged, not invented. The README lists what is not in this repo (CMS pages, media, Style Editor settings, Code Injection).
- Keep the readable source in `custom.css`; do not commit Squarespace's compiled one-line output.

## Decisions

Docs policy: [`.cursor/rules/docs.mdc`](.cursor/rules/docs.mdc). Open decisions go in `docs/open-decisions.md`; made decisions go in the doc they change plus one dated line in `docs/DECISIONS.md`. Create either file when first needed.
