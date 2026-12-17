# The ∫ logo (kept in case we go back to it)

The page's logo is the hand-written Σ. These are the same files for the hand-written ∫ (half S, slanted 12°), in the same round key.

To switch back:

1. Copy `logo.svg`, `logo-32.png` and `logo-180.png` into `icons/`, and `favicon.ico` into the top folder, replacing the Σ ones.
2. In `index.html`, replace the `<g class="ink">…</g>` inside the header's `<svg class="logo">` with the one from this `logo.svg`.
3. Change the `?v=` tag on the four logo links in `index.html` (for example to `?v=integral3`), so browsers load the new icons.
