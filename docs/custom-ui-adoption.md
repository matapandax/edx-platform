# Prodicei UI Adoption Notes

This branch adopts the first, theme-only layer of the Prodicei visual customizations into the Koa baseline.

## Adopted

- `themes/comprehensive/`
  - Main ICEI theme wrapper.
  - Header and navbar templates.
  - Footer template.
  - Homepage/course card/partner/track templates.
  - ICEI, partner, track, and payment visual assets.
  - Theme SASS/JS assets.

- Partner/program themes:
  - `themes/gamedev/`
  - `themes/itb/`
  - `themes/its/`
  - `themes/mapua/`
  - `themes/pkbn/`
  - `themes/poltek/`
  - `themes/umn/`
  - `themes/unand/`
  - `themes/unila/`
  - `themes/xuetangx/`

- `lms/djangoapps/branding/api.py`
  - Added compatibility fallback functions used by Prodicei templates:
    - `get_header`
    - `get_partner_object`
    - `get_notifications`
    - `get_categories`
  - These fallbacks avoid requiring the full Prodicei database model layer during theme-only adoption.

- `lms/envs/common.py` and `cms/envs/common.py`
  - Enabled comprehensive theming by default.
  - Added the repository `themes/` directory to `COMPREHENSIVE_THEME_DIRS`.
  - Set `DEFAULT_SITE_THEME` to `comprehensive`.

## Not Adopted Yet

- `lms/templates/dashboard-*` custom dashboards.
- `lms/templates/cart` and payment UI.
- Xendit/commerce models, migrations, URLs, and payment flow.
- CloudSwyft scripts and generated CSV data.
- Prodicei backup folders such as `comprehensive_bak` and `templates_bak`.

## Why This Scope

The pasted production HTML maps mostly to `themes/comprehensive/lms/templates/main.html`, `themes/comprehensive/lms/templates/header/`, and `themes/comprehensive/lms/templates/footer.html`.

Dashboard, payment, partner administration, notification, and category features in Prodicei depend on custom models and migrations that are not part of a clean Koa baseline. Those should be adopted as separate backend phases.

## Known Follow-up

- Rebuild LMS/CMS assets after enabling the theme.
- If category navigation must show real categories, adopt the CourseTag and UniversityPartner data model in a later backend phase.
- If authenticated notification dropdowns are required, adopt the custom notification model and permissions in a later backend phase.
- Review macOS case-sensitive image name collisions before pushing or deploying from a case-sensitive production filesystem.
