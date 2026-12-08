---
name: image-accordion
description: Add an image accordion to a plain HTML and CSS website. A row of photo panels where the one you point at or tap opens wide and the others squeeze to make room; on a phone the panels stack. Use when someone asks for an image accordion, expanding photo panels, photos that open, or a way to show 3 to 6 services, menu groups or rooms. Pure HTML and CSS, no JavaScript at all.
---

# Image accordion

A row of photos. One is open and wide. The visitor points at or taps another one, and it opens while the rest squeeze to make room. On a phone the photos stack and the open one gets tall.

Plain HTML and CSS. This one has no JavaScript at all. No libraries, no installs, no links to other websites. It works on a phone and when the page is opened by double-click.

The working code is `demo.html` in this folder. Open it in a browser to try it.

## Before you add it

1. Read the project's own rules first: `AGENTS.md`, `CLAUDE.md`, a style guide, whatever the project has. If they and this skill do not agree, the project wins. Say where they do not agree.
2. One effect on a page. If more are asked for, add this one, let the person look at it, then ask again.
3. Check that the photos are already in the project. If they are not, stop and say which photos are needed. Never put the sample art from this skill on a real site. Never make a photo up.

## Use it when

- The business has 3 to 6 things to show side by side: services, menu groups, rooms, kinds of work.
- There is one good photo for each.

## Do not use it when

- There are more than 6. Use a plain grid.
- The photos are only for looks and there is nothing to say about each one.

## What you need

- One real photo for each panel.
- For each panel: a name of one or two words, and one sentence in the business's own words.

## Add it

1. Open `demo.html`. Copy only the two marked parts: `EFFECT HTML` and `EFFECT CSS`. Leave the rest of the demo page behind.
2. Put the CSS in the site's stylesheet.
3. Put the HTML where the services or menu section goes. Keep a normal heading above it and point `aria-labelledby` at that heading's `id`.
4. Make one `<label class="acc-panel">` for each item. Each one holds a radio button, a photo, a name and one sentence.
5. Give every radio button in this accordion the same `name`. Put `checked` on the one that should start open.
6. Write alt text for each photo.
7. If the wrong part of a photo shows, change `object-position` on `.acc-panel img`.

## Settings

| What | Where | Starts at |
| --- | --- | --- |
| How much wider the open panel is | `--acc-open` on `.acc` | `5` |
| Speed | `--acc-speed` on `.acc` | `.55s` |
| Height on a laptop | `height` on `.acc`, inside the wide screen block | `min(68vh, 540px)` |
| Height of a closed row on a phone | `height` on `.acc-panel` | `64px` |
| Height of the open row on a phone | `height` on the checked panel | `300px` |
| Part of the photo that stays in view | `object-position` on `.acc-panel img` | `50% 85%` |

## How it works for each visitor

- Finger: tap a row and it opens. The names of the closed rows stay readable.
- Mouse: the panel under the pointer opens. A click keeps it open after the pointer leaves.
- Keyboard: Tab to the photos, then the arrow keys move from one to the next. That is how radio buttons work. Keep them.
- Less motion: the panels change size with no slide.
- Very old browsers: every panel shows open, stacked, with its sentence. Nothing is hidden.

## Rules

- Phone first. Nothing may depend on hovering.
- Words stay real text, never inside a picture.
- Every photo has alt text.
- If the device asks for less motion, the panels change with no slide. Keep that part of the code.
- Never add a library, a package or a link to a file on another website.

## Check before you say it is done

1. It works when the page is opened by double-click, with no server.
2. Every closed panel still shows its name.
3. The sentence on the open panel is easy to read over the photo. If it is not, make the dark fade at the bottom stronger.
4. At 390 pixels wide the rows stack, and each closed row is tall enough for a thumb.
5. The names and sentences are true to the business.
6. No sample art or sample words from the demo are left on the page.

## Taking it out

Remove the effect's HTML and its CSS block. Put a plain list of the services back. An effect is a choice, not a requirement.

## Credits

- The effect name comes from Charles Liu's video "10 website effects AI won't add unless you NAME them".
- Code and sample art: Daniel on Purpose web effects, MIT License.
