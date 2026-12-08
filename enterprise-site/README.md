# Crousian Enterprises landing page

This is a self-contained static landing page in `enterprise-site/index.html`. It has no build step, package dependencies, database, or server process.

## Preview

The page can be opened locally by opening `index.html` in a browser.

## GitHub Pages deployment

The workflow at `.github/workflows/enterprise-pages.yml` publishes only this folder when changes are pushed to the `crousian-enterprises-site` branch.

In repository Settings → Pages, set the build and deployment source to **GitHub Actions** if it is not already enabled. The resulting project URL will be:

`https://jeremiah-crouse.github.io/crousia.com/`

A custom subdomain can be connected later by adding a CNAME file and its matching DNS record. Do not point the apex `crousia.com` domain here: that domain is already used by the existing Crousia application.

## Content integrity

No testimonials, customer logos, performance statistics, or credentials are claimed. The listed starter price and contact address should be verified before public promotion.
