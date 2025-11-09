# Reproduction of two Nuxt UI issues related to tooltips

## The issues

Both issues can be replayed in this reproduction.

### Example #1

If you have a button inside a tooltip, then hide and unhide the button - the tooltip will appear in the top left corner instead of the expected location next to the button.

### Example #2

If you have a "tooltip-enabled" button that opens a drawer, the tooltip unsolicitedly shows after closing the drawer.

## Setup

Make sure to install the dependencies:

```bash
pnpm install
```

## Development Server

Start the development server on `http://localhost:3000`:

```bash
pnpm dev
```

