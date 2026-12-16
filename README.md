<p align="center">
  <a href="https://glibiq.com"><img src="assets/preview.png" alt="Glibiq Icon — one icon family, many styles" width="100%"></a>
</p>

<h1 align="center">Glibiq Icon Community</h1>

<p align="center">
  <b>One icon family, multiple visual styles, one consistent design language.</b><br>
  The official community hub for designers, developers, startups and product teams using Glibiq.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/free_icons-3%2C441-3D5BF5" alt="3,441 free icons">
  <img src="https://img.shields.io/badge/styles-23-111111" alt="23 styles">
  <a href="https://www.npmjs.com/package/@glibiq/icons-react"><img src="https://img.shields.io/npm/v/@glibiq/icons-react?label=npm" alt="npm"></a>
  <img src="https://img.shields.io/github/stars/oyasimuiux/glibiq-community?style=flat" alt="GitHub stars">
</p>

<p align="center">
  <a href="https://glibiq.com">Website</a> ·
  <a href="https://glibiq.com/#/explore">Browse icons</a> ·
  <a href="https://glibiq.com/#/integrations">Integrations</a> ·
  <a href="https://glibiq.com/#/docs">Docs</a> ·
  <a href="../../discussions">Discussions</a> ·
  <a href="../../issues/new/choose">Request an icon</a>
</p>

---

## What is Glibiq?

Glibiq is an icon library built so every icon exists as one family across many visual styles. Pick a style for your product and every icon you need already matches it.

| | |
|---|---|
| **78,652** icons | **23** visual styles |
| **14** design categories | **3,441** free Stroke Rounded icons |

- **Formats:** SVG, JSX, PNG and WebP
- **Customise:** colour, size and stroke
- **Search:** find icons by name and keyword
- **Free pack:** every Stroke Rounded icon is free for personal and commercial use. No attribution required.

👉 **Start here:** [glibiq.com/#/explore](https://glibiq.com/#/explore)

## Free icons in this repository

The full **free Stroke Rounded pack — 3,441 SVG icons in 39 categories** — is in [`icons/`](icons). The same pack is also on the Figma Community.

- 24×24 grid, 1.5 stroke, `currentColor` — change colour with CSS
- Organised by category: `icons/<category>/<icon-name>.svg`
- Use in personal and commercial projects, no attribution required

### Install from npm

| Framework | Package |
|---|---|
| JavaScript / Web component | [`@glibiq/icons`](https://www.npmjs.com/package/@glibiq/icons) |
| React | [`@glibiq/icons-react`](https://www.npmjs.com/package/@glibiq/icons-react) |
| React Native | [`@glibiq/icons-react-native`](https://www.npmjs.com/package/@glibiq/icons-react-native) |
| Vue 3 | [`@glibiq/icons-vue`](https://www.npmjs.com/package/@glibiq/icons-vue) |
| Svelte | [`@glibiq/icons-svelte`](https://www.npmjs.com/package/@glibiq/icons-svelte) |
| Angular | [`@glibiq/icons-angular`](https://www.npmjs.com/package/@glibiq/icons-angular) |

```bash
npm install @glibiq/icons-react
```

```jsx
import { GlibiqIcon } from "@glibiq/icons-react";
import { HomeIcon } from "@glibiq/icons-react/icons";

<GlibiqIcon icon={HomeIcon} size={24} color="currentColor" strokeWidth={1.5} />
```

Icon names are the file names in PascalCase + `Icon`: `shopping-cart` → `ShoppingCartIcon`.

### Use from the CDN (no install)

Every icon is served free from jsDelivr. Replace `<category>/<name>`:

```
https://cdn.jsdelivr.net/gh/oyasimuiux/glibiq-community@main/icons/<category>/<name>.svg
```

```html
<!-- As an image -->
<img src="https://cdn.jsdelivr.net/gh/oyasimuiux/glibiq-community@main/icons/shopping-ecommerce/discount-percent.svg" width="24" height="24" alt="Discount">

<!-- As a CSS mask: takes any colour -->
<span style="display:inline-block;width:24px;height:24px;background:#3D5BF5;
  -webkit-mask:url(https://cdn.jsdelivr.net/gh/oyasimuiux/glibiq-community@main/icons/shopping-ecommerce/discount-percent.svg) center/contain no-repeat;
  mask:url(https://cdn.jsdelivr.net/gh/oyasimuiux/glibiq-community@main/icons/shopping-ecommerce/discount-percent.svg) center/contain no-repeat"></span>
```

### Download

- **Whole pack:** click **Code → Download ZIP** at the top of this page
- **One icon:** open it in [`icons/`](icons) and click **Download raw file**
- **Search by name, then copy SVG/JSX:** [glibiq.com/#/explore](https://glibiq.com/#/explore)

⭐ **Star this repo** to get notified when new free icons are added.

Want other styles (Solid, Duotone, Sharp, 3D and more)? Every icon comes in 23 styles at [glibiq.com](https://glibiq.com/#/pricing).

## Use it in your tools

All integrations are in beta and follow the same free and premium rules. Setup steps for each one live on the website so they always stay current.

| Area | Tools |
|---|---|
| Design | Figma, Penpot |
| Code editor & terminal | VS Code extension, command-line tool |
| Frameworks | Web component (HTML), React, React Native, Vue 3, Svelte, Angular, Flutter |
| AI agents | MCP server for Claude, Cursor and other MCP clients |

📘 Setup guides: [Integrations](https://glibiq.com/#/integrations) · [Developers](https://glibiq.com/#/developers) · [MCP server](https://glibiq.com/#/mcp)

> JavaScript packages are on npm (see above). Flutter installs from Glibiq.

## Who this community is for

- **Designers** — discover styles and categories, use Figma and Penpot workflows, request icons and styles, report visual inconsistencies.
- **Developers** — find integration guides, ask technical questions, report bugs, request frameworks.
- **Startups & product teams** — explore what Glibiq offers, share product needs, ask how to use Glibiq in your product.
- **AI tool builders** — connect agents to Glibiq through the MCP server and share feedback.

## What you can do here

| I want to… | Go to |
|---|---|
| Request a new icon | [Icon request](../../issues/new?template=icon_request.yml) |
| Report a bug | [Bug report](../../issues/new?template=bug_report.yml) |
| Suggest a feature or integration | [Feature request](../../issues/new?template=feature_request.yml) |
| Ask a question | [Q&A discussions](../../discussions/categories/q-a) |
| Share an idea | [Ideas discussions](../../discussions/categories/ideas) |
| Show what you built | [Show and tell](../../discussions/categories/show-and-tell) |

Popular requests are reviewed by the Glibiq team and labelled `planned` or `completed` so you can follow progress.

## shadcn/ui

Add any free icon as a component you own:

```bash
npx shadcn@latest add https://glibiq.com/r/home.json
```

## Licence

This repository contains the free Stroke Rounded pack and community documentation. It does not contain premium icons or application source code. The icons are free to use but are **not** open source.

- **Free Stroke Rounded icons (this repository):** open source under [CC BY 4.0](LICENSE). No credit needed in your own sites, apps and designs. If you share the icon files themselves, credit “Icons by Glibiq (glibiq.com)”. See [icons/LICENSE.md](icons/LICENSE.md).
- **Premium styles:** included in paid plans.

Read the full [Licence Agreement](https://glibiq.com/#/license) · See [plans](https://glibiq.com/#/pricing)

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) and our [Code of Conduct](CODE_OF_CONDUCT.md). For help, see [SUPPORT.md](SUPPORT.md).

---

<p align="center">Made by the Glibiq team · <a href="https://glibiq.com">glibiq.com</a></p>
