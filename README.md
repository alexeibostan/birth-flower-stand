# Birth flower stand designer

A single page where a visitor picks a birth month, types a name and turns the phone stand around in 3D.

## Files

- `index.html`: the page (markup, styles and script in one file)
- `model.json`: the base and arch of the stand, exported from `phone_stand.scad` (triangle positions in hundredths of a millimetre)

Both files must stay in the same folder. The page loads three.js r128 from cdnjs and jsDelivr, and the Pacifico and Figtree fonts from Google Fonts.

## Before you put it online

Open `index.html`, find `const INSTAGRAM_USER = '';` near the top of the script and put the Instagram account name between the quotes, without the @. Until then the "Message us on Instagram" button opens Instagram's home page.

## Visitor counts

The page counts visits and clicks on the Instagram button with [Simple Analytics](https://www.simpleanalytics.com), which sets no cookies. The name a visitor types is never sent.

The numbers are in the Simple Analytics dashboard for `alexeibostan.github.io`. If the site moves to another domain, add that domain to the account and change `data-hostname` near the bottom of `index.html`. Clicks on the button are sent as the event `instagram_click`.

## GitHub Pages

1. Create a public repository and add `index.html` and `model.json` at its top level.
2. In the repository, open Settings, then Pages.
3. Under "Build and deployment", choose "Deploy from a branch", pick `main` and `/ (root)`, and save.
4. After a minute or two the site is at `https://<your-user>.github.io/<repository>/`.

## Try it on your computer

The page reads `model.json` with `fetch`, which browsers block for files opened straight from disk. Serve the folder instead:

    npx http-server -p 8000 -c-1

and open `http://localhost:8000/`. If `model.json` cannot be loaded, the page falls back to a simpler hand-built copy of the stand.

All rights reserved: the design and the files in this repository are not licensed for reuse.
