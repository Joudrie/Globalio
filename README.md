# Globalio

This repo publishes **https://globalio.app** on GitHub Pages. The code lives in
[Joudrie/Global](https://github.com/Joudrie/Global); nothing here needs editing.

- `.github/workflows/publish.yml` checks Global's `main` branch every 15 minutes
  and publishes it when it has changed. To publish straight away: Actions >
  "Publish globalio.app" > Run workflow.
- `deployed.txt` is the Global commit globalio.app is serving
  (also at https://globalio.app/version.txt).
- The test site, https://joudrie.github.io/Global/, is published by Global itself.

Pages settings: Source is **GitHub Actions**, custom domain **globalio.app**,
**Enforce HTTPS** on. DNS (at Squarespace): four `A` records for `@` pointing to
185.199.108.153, 185.199.109.153, 185.199.110.153 and 185.199.111.153, and a
`CNAME` for `www` pointing to `joudrie.github.io`.
