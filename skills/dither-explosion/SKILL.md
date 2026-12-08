---
name: dither-explosion
description: Add a dither explosion to a plain HTML and CSS website. A picture drawn with tiny squares, like an old computer screen, that bursts away from the pointer or a tap and falls back into place. Use when someone asks for a dither effect, a pixel burst, squares that explode, a retro pixel image, or a bold way to show a sign, a product or a flower. No libraries. Ships with a dot maker page that turns the real photo into the data file. Works on a phone, with JavaScript off and with motion turned off.
---

# Dither explosion

A picture drawn with tiny squares, like an old computer screen. When the visitor points at it or taps it, the squares burst away from that spot and fall back into place.

Plain HTML, CSS and a little JavaScript. No libraries, no installs, no links to other websites. It works on a phone and when the page is opened by double-click.

The working code is `demo.html` in this folder. Open it in a browser to try it.

## Before you add it

1. Read the project's own rules first: `AGENTS.md`, `CLAUDE.md`, a style guide, whatever the project has. If they and this skill do not agree, the project wins. Say where they do not agree.
2. One effect on a page. If more are asked for, add this one, let the person look at it, then ask again.
3. Check that the photo is already in the project. If it is not, stop and say which photo is needed. Never put the sample art or the sample data file from this skill on a real site. Never make a photo up.
4. This effect needs a data file made from the real photo. Read [dot-maker.md](dot-maker.md) before you start.

## Use it when

- There is one bold, simple picture: a sign, a product, a flower, a logo shape.
- The section is dark. Light squares on a dark background look best.

## Do not use it when

- The picture is a face. Dither makes faces hard to read. A particle portrait fits that better.
- The picture has small details that matter, like a menu.

## What you need

- One real photo with strong light and dark.
- The data file `dither-data.js`, made from that photo with the dot maker in this folder.

## Add it

1. Make the data file first. In the dot maker, pick Dither explosion.
2. Open `demo.html`. Copy only the three marked parts: `EFFECT HTML`, `EFFECT CSS` and `EFFECT JS`. Leave the rest of the demo page behind.
3. Put the CSS in the site's stylesheet. Put the JavaScript in the site's script file, or in a new `effects.js` loaded once before `</body>` with `<script src="effects.js" defer></script>`. If the project has its own rule for where code goes, follow that.
4. Put the HTML where the picture goes. The real `<img>` stays. It is what shows if the script or the data file is missing, and its alt text is what a screen reader reads.
5. Load the data file before the effect's script: `<script src="dither-data.js" defer></script>` goes above the script that holds the effect.
6. Set `--dx-dot` and `--dx-bg` from the site's own colors. Match them to the dot maker's box: light squares on a dark background if the box was not ticked.

## Settings

These are in `LOOK` at the top of the script.

| What | Name | Starts at |
| --- | --- | --- |
| How wide one burst is, in pixels | `reach` | `120` |
| How hard a burst throws the squares | `blast` | `17` |
| How hard the pointer keeps pushing | `push` | `3.2` |
| How fast a square goes home | `spring` | `0.034` |
| How soon it settles | `drag` | `0.87` |

## How it works for each visitor

- Mouse: one burst when the pointer comes in. It keeps pushing while it moves, and can burst again after a short rest. A click is a burst too.
- Finger: one tap is one burst. A finger can still scroll the page.
- No JavaScript, or no data file: the real photo.
- Less motion: the squares are drawn once and sit still.

## Rules

- Phone first. Nothing may depend on hovering.
- Words stay real text, never inside a picture.
- The real photo stays in the HTML with alt text, even when squares are drawn over it.
- If the device asks for less motion, the effect holds still and still shows everything. Keep that part of the code.
- The page reads fine with JavaScript off. Keep that part too.
- Never add a library, a package or a link to a file on another website. Never write the data file by hand.

## Check before you say it is done

1. It works when the page is opened by double-click, with no server.
2. With nobody touching it, the picture is easy to recognize.
3. After a burst, every square comes back. None are left floating.
4. On a phone, the burst is smooth. If it is not, remake the file with less detail.
5. Take the data file away for a moment. The real photo shows.
6. No sample art, sample data or sample words from the demo are left on the page, and `dot-maker.html` is not in the site folder.

## Taking it out

Remove the effect's HTML, its CSS block, its JavaScript and the data file. Keep the real photo as a plain photo. An effect is a choice, not a requirement.

## Credits

- The effect name comes from Charles Liu's video "10 website effects AI won't add unless you NAME them".
- Code, dot maker and sample art: Daniel on Purpose web effects, MIT License.
