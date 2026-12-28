# blog-assets

Public dark-mode header graphics, theme background, and auto-generated sidebar widgets for [srivastavaprasoon.blogspot.com](https://srivastavaprasoon.blogspot.com).

## Repository Structure

- `headers/` — 55 minimalist 16:9 (`1200×675`) dark-mode post header graphics.
- `theme/blog-background-contempo-dark.jpg` — Custom `1920×1080` Contempo Dark background image.
- `theme/linkedin-avatar.jpg` — Profile avatar used by the LinkedIn sidebar widget.
- `widgets/profile.json` — Editable profile details for the LinkedIn card.
- `widgets/linkedin-badge.html` — Auto-generated zero-script HTML snippet for Blogger's HTML/JavaScript gadget.
- `widgets/linkedin-badge-embed.html` — Standalone zero-script embed page (for optional GitHub Pages `<iframe>` auto-updates).
- `scripts/generate_linkedin_widget.py` — Generator script run monthly by GitHub Actions (`.github/workflows/update-linkedin-widget.yml`).

## Monthly Automation

The GitHub Actions workflow **Monthly LinkedIn Widget Generator** runs automatically on the **1st of every month at 09:00 UTC** (as well as whenever `widgets/profile.json` or `theme/linkedin-avatar.jpg` is updated, or manually via **Actions → Run workflow**).

To update your title, company, or headshot at any time:
1. Edit `widgets/profile.json` (or upload a new `theme/linkedin-avatar.jpg`).
2. GitHub Actions automatically regenerates `widgets/linkedin-badge.html` and `widgets/linkedin-badge-embed.html`.
