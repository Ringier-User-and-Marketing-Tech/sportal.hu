# sportal.hu

HTML email templates and includes for Ringier Hungary - Sportal.hu (Sailthru client 9645), mirrored read-only from Sailthru on 2026-12-17: 29 HTML templates, 12 includes. Sailthru is the source of truth: when they differ, Sailthru wins.

## Layout

- `templates/<name>.html`: HTML code, named exactly as in Sailthru
- `templates/<name>.txt`: plain-text version, where one exists
- `templates/<name>.meta.json`: subject, preheader, sender, setup, test vars, data feed, link params, labels, last modified
- `includes/<name>.html`: referenced as `{include "<name>"}`
- `account.json`: account details and template index

Drag-and-drop (visual editor) templates (928) are not included. Earlier versions of this repo are kept in the git history.
