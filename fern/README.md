# Pinin.ai Documentation

This repository holds the source of the documentation site and API docs for [Pinin.ai](https://pinin.ai), built with [Fern](https://buildwithfern.com).

- **Live docs:** https://pininai.docs.buildwithfern.com
- **Product:** https://pinin.ai
- **Developer console:** https://pinin.ai/developers/

## About Pinin

Pinin is an AI-powered photo restoration, colorization, and enhancement platform. It repairs scratches, tears, creases, fading, water damage, and mould; adds natural color to black-and-white photos; and sharpens and upscales images up to 4K (4000 × 4000 px). Pinin preserves faces and never invents details that weren't in the original.

Pinin is named after Giuseppina "Pinin" Brambilla Barcilon, the art restorer who spent more than 20 years restoring Leonardo da Vinci's *The Last Supper* in Milan.

## Repository structure

```
fern/
├── fern.config.json        # Fern organization and CLI version
├── docs.yml                # Site config: navigation, colors, fonts, logo, navbar links
├── styles.css              # Custom styles
├── docs/
│   ├── assets/             # Logos, favicon, images, and font CSS
│   ├── changelog/          # Changelog entries
│   └── pages/
│       ├── welcome.mdx     # Home page
│       ├── getting-started/
│       ├── features/
│       ├── restoration-guide/
│       ├── pricing/
│       ├── api/            # API Reference pages
│       ├── enterprise/
│       └── privacy-security.mdx
└── snippets/               # Reusable MDX snippets
```

- To edit a page, change its `.mdx` file under `fern/docs/pages/`.
- To add a page, create the `.mdx` file and add it to `navigation` in `fern/docs.yml`.
- Colors (`#00A859` light / `#00CC4B` dark), typography (DM Sans), and the logo are set in `fern/docs.yml`.

## Run locally

Install the Fern CLI:

```bash
npm install -g fern-api
```

From the repository root:

```bash
fern check               # validate the configuration
fern docs dev            # preview the site locally
fern generate --docs     # build and publish the site
```

Pushes to the default branch publish the site through GitHub Actions.

## The Pinin API

The Pinin REST API lets you restore photos programmatically. Submit an image by URL, multipart upload, or base64 to `POST https://pinin.ai/api/v1/restorations`, choose a mode (`all-in-one`, `dust-and-scratches`, `deblur-upscale`, `colorization`, or `upscale`), and get the result by polling or through a signed webhook. Requests are authenticated with a Bearer token.

> **API access requires the Enterprise plan.**

- API Reference in these docs: https://pininai.docs.buildwithfern.com/api-reference/overview
- Full API reference on pinin.ai: https://pinin.ai/developers/docs/

## Privacy

Photos uploaded to Pinin are encrypted in transit and during processing, are never sold or used to train AI, and are automatically deleted within 30 days. Pinin is made in Italy and is GDPR-compliant.

## License

© Pinin.ai. All rights reserved. The documentation content in this repository is provided for Pinin.ai customers and developers.
