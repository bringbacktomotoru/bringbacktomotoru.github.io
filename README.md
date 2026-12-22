# Bring Back Tomotoru

The website for Bring Back Tomotoru, a fan-led preservation project for *Tomotoru*, also known as *Hello Kitty Happy Life*. It helps players choose between the Offline and Online Android APKs and links to installation and verification guidance.

## Local preview

From the repository root, run:

```sh
python3 -m http.server
```

Then open <http://localhost:8000/> in a browser. Press `Ctrl+C` to stop the server.

## Site structure

- `index.html` — homepage and Android download information
- `style.css` — responsive site styles
- `images/` and `favicon.png` — site artwork and icon
- `robots.txt`, `sitemap.xml`, and `llms.txt` — crawler and site information
- `.github/workflows/pages.yml` — GitHub Pages build and deployment workflow

## Deployment

GitHub Actions deploys the static site to GitHub Pages when changes are pushed to `main`, or when the workflow is manually run. The workflow stages the published files, uploads a Pages artifact, and deploys it. GitHub Pages must be configured to use GitHub Actions as its source.

## Project links

- [Builds and releases](https://github.com/bringbacktomotoru/builds) — Android APK downloads
- [Game](https://github.com/bringbacktomotoru/game) — game preservation project and installation guidance
- [Offline app](https://github.com/bringbacktomotoru/offline) — offline app implementation
- [Server](https://github.com/bringbacktomotoru/server) — online service
- [Textures](https://github.com/bringbacktomotoru/textures) — editable PNG textures and Blender-ready 3D models
- [Tools](https://github.com/bringbacktomotoru/tools) — project tools

## Contributing and security

See the organization-wide [contributing guidelines](https://github.com/bringbacktomotoru/.github/blob/main/CONTRIBUTING.md) and [security policy](https://github.com/bringbacktomotoru/.github/blob/main/SECURITY.md).
