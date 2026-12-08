---
name: parallax-3d
description: Add a 3D parallax photo to a plain HTML and CSS website. One photo split into a back layer and a cut-out front layer that slide at different speeds as the visitor moves the mouse or scrolls, so a flat photo feels deep. Use when someone asks for a 3D photo, a parallax image, a depth effect, or a way to make a photo of the owner in the shop or a product on the counter pop. No libraries. Works on a phone, with JavaScript off and with motion turned off.
---

# 3D parallax

One photo, split into a back layer and a front layer. The two layers slide at different speeds as the visitor moves the mouse or scrolls, so a flat photo feels deep.

Plain HTML, CSS and a little JavaScript. No libraries, no installs, no links to other websites. It works on a phone and when the page is opened by double-click.

The working code is `demo.html` in this folder. Open it in a browser to try it.

## Before you add it

1. Read the project's own rules first: `AGENTS.md`, `CLAUDE.md`, a style guide, whatever the project has. If they and this skill do not agree, the project wins. Say where they do not agree.
2. One effect on a page. If more are asked for, add this one, let the person look at it, then ask again.
3. Check that the photos are already in the project. If they are not, stop and say which photos are needed. Never put the sample art from this skill on a real site. Never make a photo up.

## Use it when

- There is one strong photo with a clear subject in front and a place behind it: the owner in the shop, a product on the counter, the sign in front of the building.

## Do not use it when

- The photo has no clear front and back, like a flat wall or a group shot.
- The subject cannot be cut out cleanly. A ragged edge ruins it.

## What you need

Two files of the same size:

1. The back: the place with nothing in front. The best way is two photos from the same spot, one empty and one with the subject.
2. The front: the subject cut out, with a clear background, saved as a PNG. It sits in the same place it had in the photo.

AI may clear the background of the real photo to make the front. If there is only one photo, AI may remove the subject from a copy to make the back. Say that is what you are doing, and check that the project's rules allow it. AI may not draw the subject.

## Add it

1. Open `demo.html`. Copy only the three marked parts: `EFFECT HTML`, `EFFECT CSS` and `EFFECT JS`. Leave the rest of the demo page behind.
2. Put the CSS in the site's stylesheet. Put the JavaScript in the site's script file, or in a new `effects.js` loaded once before `</body>` with `<script src="effects.js" defer></script>`. If the project has its own rule for where code goes, follow that.
3. Put the HTML where the photo goes.
4. The back photo is the `<img>`. Write alt text that describes the whole picture, the subject included.
5. The front photo's path goes in the stylesheet, in `background` on `.px-front`.
6. Set `aspect-ratio` on `.px` to the shape of the two files.

## Settings

| What | Where | Starts at |
| --- | --- | --- |
| How far the whole photo leans | `--px-tilt` on `.px` | `5deg` |
| How far the back slides | `--px-back` on `.px` | `1.6%` |
| How far the front slides | `--px-front` on `.px` | `2.4%` |
| Extra size so the edges never show | `scale(1.08)` on both layers | `1.08` |

If you raise the slide numbers, raise the scale too, or a gap shows at the edge.

## How it works for each visitor

- Mouse: the layers follow the pointer and the photo leans a little.
- Finger: the layers shift as the photo scrolls up the screen. That is all a phone needs.
- No JavaScript: the photo sits flat. Both layers show.
- Less motion: the photo sits flat and still.

## Rules

- Phone first. Nothing may depend on hovering.
- Words stay real text, never inside a picture.
- Every photo has alt text.
- If the device asks for less motion, the effect holds still and still shows everything. Keep that part of the code.
- The page reads fine with JavaScript off. Keep that part too.
- Never add a library, a package or a link to a file on another website.

## Check before you say it is done

1. It works when the page is opened by double-click, with no server.
2. At rest, the subject sits where it belongs. Feet on the floor, hands on the counter.
3. Move the mouse to each corner. No gap shows at any edge.
4. The edge of the cutout is clean. No halo, no missing fingers.
5. On a phone, scroll it up and down. The shift is small and smooth.
6. No sample art or sample words from the demo are left on the page.

## Taking it out

Remove the effect's HTML, its CSS block and its JavaScript. Put the original photo back as a plain photo. An effect is a choice, not a requirement.

## Credits

- The effect name comes from Charles Liu's video "10 website effects AI won't add unless you NAME them".
- Code and sample art: Daniel on Purpose web effects, MIT License.
