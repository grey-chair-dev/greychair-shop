# Grey Chair Tea

Website for a tea shop in Batavia, Ohio: blends, events, recipes and a tea finder.

<p align="center"><img src="docs/screenshot.png" width="760" alt="Home page of Grey Chair Tea"></p>

## Run it

You need Node.js 18 or newer.

```bash
git clone https://github.com/grey-chair-dev/greychair-shop.git
cd greychair-shop
npm install
npm run dev
```

Open <http://localhost:3000>.

Optional: to try the tea finder, create `.env.local` with:

```bash
VITE_GEMINI_API_KEY=your_key_here
```

`npm run build` writes the static site to `dist/`, and `npm run preview` serves that build.

## What is in it

Home, shop, events, recipes, about, visit and contact views, plus a Gemini-backed tea finder.

Built with React, TypeScript and Vite.

## Before you publish

- **Phone numbers are 555 placeholders.** Replace them.
- **Forms do not send anything.** Submitting only updates the page. Connect them to a form service or a server first.
- **The Gemini key ends up in the browser bundle.** Anyone can read it from the deployed site. Move the call behind a server, or restrict the key, before publishing.
