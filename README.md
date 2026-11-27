# newtbook.github.io

<p align="center">
  <a href="https://newtbook.github.io">
    <img src="src/assets/img/newtbook-logo.svg" alt="Newtbook Logo" width="140" />
  </a>
</p>

<p align="center">
  Official marketing website and documentation for <strong>Newtbook</strong> — the offline-first, browser-native Markdown notebook.<br />
  Live at <a href="https://newtbook.github.io"><strong>newtbook.github.io</strong></a>
</p>

---

## Stack

- **[Eleventy (11ty) v3](https://www.11ty.dev/)** — Static site generator using Nunjucks templates
- **[Tailwind CSS v3](https://tailwindcss.com/)** — Utility-first styling compiled to static CSS
- **GitHub Actions** — Automated build and deployment to GitHub Pages (`.github/workflows/deploy.yml`)

## Local Development

```bash
npm install
npm start
```

## Production Build

```bash
npm run build
```

Static output is written to `_site/`.

## License

MIT
