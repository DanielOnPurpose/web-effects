---
name: liquid-distortion
description: Add a liquid distortion to a photo on a plain HTML and CSS website. The photo ripples like water where the visitor points or taps, then goes still. Use when someone asks for a liquid, ripple, water or wobble effect on an image, or wants one hero photo of food, flowers, paint or fabric to feel alive. No libraries. Works on a phone, with JavaScript off and with motion turned off.
---

# Liquid distortion

A photo that ripples like water where the visitor points. A fast move makes a bigger ripple. Take the pointer away and the photo goes still.

Plain HTML, CSS and a little JavaScript. No libraries, no installs, no links to other websites. It works on a phone and when the page is opened by double-click.

The working code is `demo.html` in this folder. Open it in a browser to try it.

## Before you add it

1. Read the project's own rules first: `AGENTS.md`, `CLAUDE.md`, a style guide, whatever the project has. If they and this skill do not agree, the project wins. Say where they do not agree.
2. One effect on a page. If more are asked for, add this one, let the person look at it, then ask again.
3. Check that the photo is already in the project. If it is not, stop and say which photo is needed. Never put the sample art from this skill on a real site. Never make a photo up.

## Use it when

- There is one strong hero photo that should feel alive: food, flowers, water, fabric, fresh paint, a shiny car.

## Do not use it when

- The photo is a close-up of a face. A bent face looks wrong. Use a 3D parallax or a plain photo.
- The photo has words in it, like a menu board. Bent words cannot be read.

## What you need

- One real photo.

## Add it

1. Open `demo.html`. Copy only the three marked parts: `EFFECT HTML`, `EFFECT CSS` and `EFFECT JS`. Leave the rest of the demo page behind.
2. Put the CSS in the site's stylesheet. Put the JavaScript in the site's script file, or in a new `effects.js` loaded once before `</body>` with `<script src="effects.js" defer></script>`. If the project has its own rule for where code goes, follow that.
3. Put the HTML where the photo goes. It has two parts: the `<figure>` and a small `<svg>` with the filter in it. Keep both. The `<svg>` goes on the page one time.
4. The photo path goes in two places and both must be the same photo: `src` on the `<img>`, and `background-image` on `.liq-wet` in the stylesheet.
5. Write alt text on the `<img>`.
6. Set `aspect-ratio` on `.liq` to the shape of the photo.

## Settings

These are at the top of the script.

| What | Name | Starts at |
| --- | --- | --- |
| Size of the wet spot, in pixels | `SPOT` | `160` |
| How much it bends when the pointer is still | `REST` | `26` |
| The most it ever bends | `MOST` | `95` |
| How tight the ripples are | `WAVE` | `0.011` and `0.017` |

Smaller `WAVE` numbers make wide, slow ripples. Bigger numbers make tight ones.

## How it works for each visitor

- Mouse: the wet spot follows the pointer. It fades when the pointer leaves.
- Finger: one tap makes one ripple at that spot, then the photo goes still. A finger can still scroll the page.
- Keyboard: there is nothing to operate. It is a photo.
- No JavaScript: a normal photo.
- Less motion: a normal photo. The bending copy is turned off.

## Rules

- Phone first. Nothing may depend on hovering.
- Words stay real text, never inside a picture.
- Every photo has alt text. The real photo stays in the HTML.
- If the device asks for less motion, the effect holds still and still shows everything. Keep that part of the code.
- The page reads fine with JavaScript off. Keep that part too.
- Never add a library, a package or a link to a file on another website.

## Check before you say it is done

1. It works when the page is opened by double-click, with no server.
2. With nobody touching it, the photo is sharp and still.
3. Bring the pointer in slowly. If you see a doubled edge, the two photo paths or the two fits do not match.
4. Look at it in Safari or on an iPhone, not only in Chrome. It leans on an SVG filter. If it does not ripple there, it must still show as a normal photo.
5. It does not make the page feel slow on a phone. If it does, make `SPOT` smaller.
6. No sample art or sample words from the demo are left on the page.

## Taking it out

Remove the effect's HTML (the `<figure>` and the `<svg>`), its CSS block and its JavaScript. Put one plain photo back. An effect is a choice, not a requirement.

## Credits

- The effect name comes from Charles Liu's video "10 website effects AI won't add unless you NAME them".
- Code and sample art: Daniel on Purpose web effects, MIT License.
