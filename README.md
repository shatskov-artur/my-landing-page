# MYBIKE — landing page

A responsive marketing landing page for a bicycle rental brand, built from a design mockup with
hand-written HTML and SCSS. No CSS framework, no component library.

**[▶ Open it](https://shatskov-artur.github.io/my-landing-page/)**

## What it is

A single-page site with five sections — navigation, about, bike comparison, product details and a
contact form — laid out to match a fixed design and to hold that layout from a 320 px phone up to
a desktop viewport.

## How it is built

Styles are organised **block by block, BEM-style**, rather than as one stylesheet:

```
src/styles/blocks/     one file per block — header, nav, menu, bike,
                       compare-bikes, details, contact, footer …
src/styles/utils/      variables, mixins, breakpoints
src/styles/index.scss  entry point that composes them
src/index.html         markup
```

Every visual block owns its file, and its class names say where they belong (`bike__image`,
`nav__link`, `contact-us__form`). The point is that changing one section means opening one file,
and a class name in the markup tells you which file that is — which stops the usual landing-page
outcome where every stylesheet edit risks a side effect three sections away.

Layout is done with flexbox and CSS grid over a shared breakpoint set from `utils`, so the
responsive rules are declared in one place instead of being scattered as one-off media queries.

The burger menu is the only piece of interaction, handled with the `:target` pseudo-class and an
anchor rather than JavaScript — the page ships with essentially no runtime script.

## Running locally

```bash
npm install
npm start      # dev server
npm test       # layout tests
npm run build  # production build
```

## Stack

HTML5, SCSS with BEM, flexbox and CSS grid, Parcel, Cypress.

## Origin

Built as a Mate Academy course project from a supplied Figma design. The scaffold — build config,
linting and test harness — came from the course template; the markup and all stylesheets are mine.
