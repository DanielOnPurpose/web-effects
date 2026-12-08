---
name: spiral-gallery
description: Add a spiral gallery hero to a plain HTML and CSS website. Small round photos sit in a spiral around the headline, open out once, then turn as the visitor scrolls. Use when someone asks for a spiral gallery, photos around the headline, a swirling photo hero, or a way to show many small products like flowers, cakes, nails, plants or jewelry. No libraries. Works on a phone, with JavaScript off and with motion turned off.
---

# Spiral gallery

Small round photos sit in a spiral around the headline. They open out from the middle one time. Then they turn as the visitor scrolls. On a laptop they also lean toward the mouse.

Plain HTML, CSS and a little JavaScript. No libraries, no installs, no links to other websites. It works on a phone and when the page is opened by double-click.

The working code is `demo.html` in this folder. Open it in a browser to try it.

## Before you add it

1. Read the project's own rules first: `AGENTS.md`, `CLAUDE.md`, a style guide, whatever the project has. If they and this skill do not agree, the project wins. Say where they do not agree.
2. One effect on a page. If more are asked for, add this one, let the person look at it, then ask again.
3. Check that the photos are already in the project. If they are not, stop and say which photos are needed. Never put the sample art from this skill on a real site. Never make a photo up.

## Use it when

- The business makes many small things that look good: flowers, cakes, nails, plants, jewelry, piñatas.
- It goes at the very top of the page, as the hero.

## Do not use it when

- There are fewer than 8 good photos.
- The photos need to be seen big to make sense. Round and small hides detail.
- The headline is long. The words in the middle must stay short.

## What you need

- 8 to 14 real photos, cropped square, with the subject in the middle.
- The same treatment on every photo so they look like one set. Keep each file small, about 400 pixels wide.
- A headline of about six words, one short line under it and one button.

## Add it

1. Open `demo.html`. Copy only the three marked parts: `EFFECT HTML`, `EFFECT CSS` and `EFFECT JS`. Leave the rest of the demo page behind.
2. Put the CSS in the site's stylesheet. Put the JavaScript in the site's script file, or in a new `effects.js` loaded once before `</body>` with `<script src="effects.js" defer></script>`. If the project has its own rule for where code goes, follow that.
3. Put the HTML at the top of the page as the hero.
4. Keep the words first in the HTML and the list of photos second. A screen reader then reads the headline before the photos.
5. Make one `<li>` for each photo. The stylesheet numbers them by their order, up to fourteen.
6. Set `--sg-n` on `.sg` to the number of photos.
7. Write alt text for each photo.
8. Set `--sg-bg` to the site's hero color. The section and the soft patch behind the words both use it.

## Settings

| What | Where | Starts at |
| --- | --- | --- |
| Number of photos | `--sg-n` | `12` |
| Turn between one photo and the next | `--sg-step` | `47deg` |
| Photo size on a phone | `--sg-size` | `15vw` |
| Side to side: where the spiral starts, and how far it grows | `--sg-rx0`, `--sg-rxg` | `39vw`, `9vw` |
| Up and down: the same two numbers | `--sg-ry0`, `--sg-ryg` | `29svh`, `12svh` |
| How much it turns with the scroll | the `0.16` in the script | `0.16` |
| How much it leans toward the mouse | the `34` in the script | `34` |

The wide screen block sets its own size and spread. Change both places if you change one.

## How it works for each visitor

- Finger: the photos turn as the page scrolls. They do not catch taps, so the button always works.
- Mouse: they turn with the scroll and lean toward the pointer.
- No JavaScript: the spiral sits still. Everything shows.
- Less motion: no opening move and no turning. The spiral sits still.

## Rules

- Phone first. Nothing may depend on hovering.
- Words stay real text, never inside a picture.
- Every photo has alt text.
- If the device asks for less motion, the effect holds still and still shows everything. Keep that part of the code.
- The page reads fine with JavaScript off. Keep that part too.
- Never add a library, a package or a link to a file on another website.

## Check before you say it is done

1. It works when the page is opened by double-click, with no server.
2. No photo sits on top of the headline or the button at 390 pixels wide, and none at laptop size.
3. Scroll slowly through the hero. The words stay easy to read the whole time.
4. The button still taps and clicks.
5. The photos look like one set: same light, same crop, same style.
6. No sample art, sample words or made-up phone numbers from the demo are left on the page.

## Taking it out

Remove the effect's HTML, its CSS block and its JavaScript. Put a plain hero with one photo back. An effect is a choice, not a requirement.

## Credits

- The effect name comes from Charles Liu's video "10 website effects AI won't add unless you NAME them".
- Code and sample art: Daniel on Purpose web effects, MIT License.
