# Debbie Rosenfeld — portfolio

Personal portfolio site. Plain HTML styled with Tailwind CSS v4, hosted on GitHub Pages at debbierosenfeld.com.

## Design
Dark, type-led direction ("Nocturne"): almost-black plum background with magenta and violet glows, a vignette and still grain.
Barlow Condensed in caps for the big headlines (hero, page titles, project names, contact heading); Barlow semibold in
sentence case for smaller headings; Barlow regular for body text. Projects are listed as a numbered set list with a
contact sheet of thumbnails. Signature: a Now / Y2K switch in the header that turns the site into a 2002 personal homepage.

Each colour has one job:
- Raspberry (#FF4D94): links, buttons, the active switch, and a few accent words and lines
- Orchid (#E7A6D8): labels and numbers (name label, role labels, section and list numbers, list bullets)
- Near-white (#F7E9F0): keyboard focus rings (black in Y2K mode)
- Amber (#FFB547): form errors only

## Structure
- `index.html`: home page (work, about, contact)
- `projects/`: one page per project: `cio-analytics.html`, `research-infographics.html`, `diagnostics.html`, `request-a-demo.html`
- `thanks.html`: shown after the contact form is sent
- `404.html`: the error page GitHub Pages shows for any address that doesn't exist
- `favicon.svg`: the tab icon (the "d")
- `og-dr.jpg`: the DR monogram shown when a link is shared and in search results; `apple-touch-icon.png`: the DR icon phones use. If you change the share image, give it a new file name so social sites don't keep showing the old one
- `fonts/`: Barlow and Barlow Condensed, hosted here instead of Google Fonts (licence in `fonts/OFL.txt`)
- `css/tailwind.css`: **the stylesheet you edit**: colours, fonts and type sizes (the `@theme` block), page defaults, and a few named components
- `css/site.css`: built from `tailwind.css`; the pages load this file. Don't edit it by hand
- `js/site.js`: sticky header, image viewer, prototype videos, the Now / Y2K switch, contact form messages, back-to-top button
- `scripts/bump-version.mjs`: updates the `?v=` cache numbers; `npm run build` runs it
- `images/`, `video/`: project media

## Editing styles (Tailwind)
Style pages with Tailwind classes in the HTML, as usual. Site-specific classes come from the tokens in `tailwind.css`:
- Colours: `bg-bg`, `text-ink`, `text-muted`, `border-line`, `text-accent` (raspberry), `text-accent-2` (orchid), `bg-surface`
- Fonts: `font-display`, `font-sans`
- Sizes that scale with the screen: `text-hero`, `text-project`, `text-pull`, `text-bio`, `text-lead`
- Spacing: `px-gutter` (page side margin), `pt-section`, `pt-hero`
- Breakpoint: `lg:` means 900px and wider; `max-lg:` means narrower than 900px

Components, for pieces repeated on many pages: `display` (headline font), `meta` (small grey text), `tag`
(role label), `sticker` (the name sticker), `btn`, `link-cta`, `field`, `setlist`/`track`, `page`,
`page-title`, `sub-title`. Utility classes override them, e.g. `class="meta text-accent"`.

Switch: the Now / Y2K buttons are `<button data-value="…">` inside `.era-switch`; js/site.js remembers the choice between pages.

Headline weight swap (home page): the `<h1 data-swap>` holds a hidden full sentence for screen readers and
`aria-hidden` parts with `data-weight`; letters near the pointer step between the loaded weights (300 / 500 / 800). Off for touch screens and reduced motion.

Y2K mode: the Now / Y2K switch turns the site into a 2002 personal homepage. Its styles are section 4 of
`tailwind.css`. Give a section `data-window="name.exe"` to make it a Windows 98 window in Y2K mode;
anything with class `y2k-only` shows only in Y2K mode.

**After changing classes or `tailwind.css`, `site.css` needs rebuilding.** You don't have to do it yourself: when you push, GitHub
rebuilds it and adds a "Rebuild site.css" commit (pull before your next change). To build it on your own computer instead (needs Node.js), from the repo root:
```
npm install      # first time only
npm run dev      # rebuilds every time you save; stop with Ctrl+C
npm run build    # one-off, minified build, then new ?v= cache numbers: run before committing
```
The Tailwind versions are pinned in `package.json`. Use `npm install --no-package-lock`, so your build matches GitHub's.
A class that isn't already used somewhere on the site won't work until you rebuild.

**Cache numbers:** the pages load `css/site.css?v=…` and `js/site.js?v=…`. `npm run build` gives them a new number so
browsers fetch the new files instead of an old cached copy. After editing only `js/site.js`, run `node scripts/bump-version.mjs`.

## Images
Images are WebP. Most have three sizes: `name.webp` (full), `name-1200.webp` and `name-800.webp`, and the pages list them
in `srcset` so phones download a smaller file. To add an image, export the three sizes, then copy an existing `<img>` tag.

## Home page thumbnails
Each project in the home page list has a contact sheet: three small frames that open on hover on desktop, and one wide image
on phones. The images are in `images/sheet/` (3:2 frames at 480×320, wide images at 960×540, saved as .webp). They're
decorative, so they have empty alt text and are hidden from screen readers; each project page has the full images.
To swap one, replace the file with the same name and size. Use finished work only, not work in progress.

## Contact form
Uses Web3Forms (web3forms.com, free plan: 250 messages a month). The form posts to Web3Forms with the access key in a
hidden field; the key only says which inbox to use, so it's fine in the page source. Manage it, or see messages, at web3forms.com.
`js/site.js` (section 7) shows a message under any field that needs fixing, changes the button to "Sending…", and shows a
LinkedIn link if Web3Forms fails or takes more than 20 seconds. Without JavaScript the form posts normally and Web3Forms
sends visitors to `thanks.html` (the `redirect` field). The hidden `botcheck` box is a spam trap.

## Checks
`tests/check_site.py` opens every page in a real browser, in both Now and Y2K modes at phone, tablet and desktop widths,
and checks layout, accessibility (contrast, image descriptions, labels, headings), script errors and missing files.
GitHub runs it on every push (`.github/workflows/checks.yml`); a red ✗ next to a commit means something needs fixing.
To run it yourself: `pip install playwright && playwright install chromium`, then `python tests/check_site.py`.

## Launch
Launched 27 November 2026: the site moved from its unlisted preview folder to the repo root, replacing the
"Coming soon" page; `noindex` was removed and the project pages got descriptive names.
