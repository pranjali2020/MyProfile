# MyProfile

Personal portfolio site. Single self-contained `index.html`: no build step, no
dependencies, no external requests. Styles and script are inline so the page
renders from one file.

**Live:** https://pranjali2020.github.io/MyProfile/

Served by GitHub Pages from `main` at `/(root)`. Because the repo is not named
`pranjali2020.github.io`, Pages is enabled explicitly in
Settings > Pages rather than automatically.

## Editing

Open `index.html` and edit directly. Push to `main` and GitHub Pages redeploys
within a minute or so.

Notable pieces:

- **Design tokens** live in the `:root` block at the top of the `<style>`.
  The palette is monochrome with no accent hue; emphasis comes from the
  `.invert` class, which swaps the whole local palette so a section renders as
  cream-on-black against the surrounding black-on-cream (or the reverse in
  light mode).
- **Theme** follows the visitor's OS setting via `prefers-color-scheme`.
  Both themes are designed; neither is an inversion of the other.
- **Hero waveform** is a `<canvas>` drawn in JS: layered high-frequency sines
  on the left resolving into a clean low-frequency wave on the right. It pauses
  when scrolled out of view and renders a single static frame under
  `prefers-reduced-motion`.
- **The A in "Atypical Voice"** fades to `--trace-dim` when the section scrolls
  into view, after a 1s hold so the full name reads first. It resets on exit so
  it replays rather than being spent on first view.
- **Résumé button** generates a formatted standalone HTML résumé as a Blob and
  downloads it. The source is the `RESUME` array near the bottom of the script.
  Open it and print to PDF for a paper copy.

## Contact details

The phone number appears only in the generated résumé, deliberately, so it is
not sitting in public HTML for scrapers. Email, LinkedIn and GitHub are on the
page.
