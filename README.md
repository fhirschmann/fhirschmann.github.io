# fhirschmann.github.io

Personal website of Fabian Hirschmann, built with [Astro](https://astro.build).

## Development

```sh
npm install
npm run dev      # dev server at http://localhost:4321
npm run build    # static build to dist/
```

Active projects share an illustrated terminal listing on the home and projects
pages, with smaller previews on the home page. Images reveal their original colours
on hover or keyboard focus; clicking or tapping an image opens its project page in a new tab.
Asset sources and generation prompts are documented in
[docs/project-images.md](docs/project-images.md).

## Deployment

Hosted on **GitHub Pages** at <https://fhirschmann.github.io/>, built and deployed
by `.github/workflows/deploy.yml` on every push to `master` (and on manual
`workflow_dispatch`).

| Setting | Value |
|---|---|
| Build | `withastro/action@v3` (`npm run build` → `dist/`) |
| Node version | pinned to 22 via `.node-version` |
| Source | GitHub Actions (`master`) |

`build.format: 'file'` keeps extensionless URLs like `/legal` and `/projects`
working cleanly.

Custom domains are not attached to GitHub Pages directly; instead, Cloudflare
301-redirects `hirschmann.email` (and `www.hirschmann.email`) to
`https://fhirschmann.github.io/`.
