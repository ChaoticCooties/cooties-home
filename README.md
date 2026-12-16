# cooties-home

The home page for `cooties.io`: a black, full-screen Game of Life in which real
Life spaceships drift past each other. When you scroll, the field tears away to
show a short page in the blog's own style.

## Run the page

```sh
npm install
npm run dev
```

Links point at `https://blog.cooties.io`. To use another copy of the blog, set
`PUBLIC_BLOG_URL`:

```sh
PUBLIC_BLOG_URL=http://localhost:4321 npm run dev
```

To check the creatures and the field, run `npm test`. To build the site into
`dist/`, run `npm run build`.

## How it works

- `src/life/creatures.ts` holds the 13 creatures, with their speed and
  discoverer.
- `src/life/world.ts` runs Conway's rule.
- `src/life/field.ts` sends creatures across on paths that don't meet, and
  clears debris that has stopped changing. Clearing debris is the one departure
  from Conway's rule.
- `src/life/view.ts` draws the field. Cells flare when they're born, cool
  through the blog's greens, and end as ASCII characters.
- `src/life/melt.ts` makes the glitched gradient that dissolves the field.
- `src/pages/index.astro` pins the splash while you scroll and moves each layer
  at its own speed. Visitors who prefer reduced motion get a still frame that
  scrolls normally. The file also holds the page text and the list of selected
  posts.
- `src/pages/404.astro` is the page for addresses that don't exist.

## Deploy the site

A push to `main` publishes the site to GitHub Pages through
`.github/workflows/deploy.yml`. In the repository settings, set the custom
domain to `cooties.io`.

## Credits

- Creature patterns and facts come from the
  [Life Lexicon](https://conwaylife.com/ref/lexicon/lex_home.htm).
- The look takes inspiration from
  [ASCII Animals](https://github.com/Pawan-webdeveloper/Ascii-Animals-extension).
  This project shares no code with it.
