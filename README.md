# MeasureGH — V5.5.23

GitHub Pages deployment of the generated static website, scientific data checkpoint v2.0.325.

Live URL: https://antimatt3r3.github.io/measurGH/

`site/` contains the published static files, adapted to the `/measurGH/` GitHub Pages subpath. The workflow in `.github/workflows/deploy-pages.yml` publishes this directory directly on pushes to `main`. Settings → Pages → Source should be GitHub Actions. No Astro or Node build is required for this deployment.

Any older Astro V3 source files retained in the repository are historical and not used by this workflow. The scientific workbook and full reproducible generator checkpoint are maintained separately, not in this public deployment.

For subsequent releases, replace `site/` with the GitHub Pages-specific static output (not a root-hosted staging ZIP). Keep this workflow, check the diff, commit and push to `main`.
