# mahwin.github.io — app privacy / support pages

GitHub Pages site hosting privacy policies for my apps.
Shared styling/config lives once at the repo root (`_config.yml`, `_layouts/default.html`).

## Add a new app (just a folder + one file)
1. Make a folder named after the app as a URL slug (lowercase, hyphens): `my-app/`
2. Add `my-app/privacy.md` starting with this front matter:
   ```
   ---
   layout: default
   title: My App — Privacy Policy
   ---
   ```
   (then the policy text)
3. Commit & push.
4. Live at: `https://mahwin.github.io/my-app/privacy.html`

That's it — no other setup per app. The root layout styles every page.
