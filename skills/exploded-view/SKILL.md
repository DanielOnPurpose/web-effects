---
name: exploded-view
description: Add an exploded view to a plain HTML and CSS website. One product sits in the middle of the screen and pulls apart into its named parts as the visitor scrolls. Use when someone asks for an exploded view, a scroll animation that takes a product apart, a "what is inside" section, or a way to show the layers of a sandwich, a gift basket, a bouquet or a kit. No libraries. Works on a phone, with JavaScript off and with motion turned off.
---

# Exploded view

One thing sits in the middle of the screen. As the visitor scrolls, it pulls apart into its parts, and each part gets a name.

Plain HTML, CSS and a little JavaScript. No libraries, no installs, no links to other websites. It works on a phone and when the page is opened by double-click.

The working code is `demo.html` in this folder. Open it in a browser to try it.

## Before you add it

1. Read the project's own rules first: `AGENTS.md`, `CLAUDE.md`, a style guide, whatever the project has. If they and this skill do not agree, the project wins. Say where they do not agree.
2. One effect on a page. If more are asked for, add this one, let the person look at it, then ask again.
3. Check that the photos it needs are already in the project. If they are not, stop and say which photos are needed. Never put the sample art from this skill on a real site. Never make a photo up.

## Use it when

- The business has one product people ask "what is in it?" about: a torta, a raspa, a gift basket, a bouquet, a tool kit.
- The parts stack from top to bottom in real life.

## Do not use it when

- There is no single product with parts. A list of services is not an exploded view. An image accordion fits that better.
- There is no way to get a separate photo of each part.

## What you need

- 3 to 6 photos, one for each part, in order from top to bottom.
- Each photo has a clear background. Take a real photo of each part on a plain surface. AI may clear the background. AI may not draw a part.
- Every part saved at the same width, for example 800 pixels wide, so they all scale the same.
- For each part: its name, and up to six words about it, in the business's own words.

## Add it

1. Open `demo.html`. Copy only the three marked parts: `EFFECT HTML`, `EFFECT CSS` and `EFFECT JS`. Leave the rest of the demo page behind.
2. Put the CSS in the site's stylesheet. Put the JavaScript in the site's script file, or in a new `effects.js` loaded once before `</body>` with `<script src="effects.js" defer></script>`. If the project has its own rule for where code goes, follow that.
3. Put the HTML where the product section goes. Do not put it inside an element that has `overflow` set or a `transform`. The sticky stage stops working there.
4. Make one `<li class="xv-part">` for each part, top part first. The stylesheet numbers them by their order, up to six.
5. Set `--mid` on `.xv-stack` to the number of parts, minus 1, divided by 2. Three parts is `1`. Four is `1.5`. Five is `2`. Six is `2.5`.
6. Write the labels as real text, not as part of the pictures.
7. Write alt text for each part photo.
8. Use only one exploded view on a page.

## Settings

| What | Where | Starts at |
| --- | --- | --- |
| Height of one part when pulled apart | `--row` on `.xv` | `clamp(84px, 15svh, 132px)` |
| How tight the parts sit when closed | `--tight` on `.xv` | one fifth of `--row` |
| How long the scroll lasts | `--xv-scroll` on `.xv` | `150vh` |
| Section color | `background` on `.xv` | set it from the site's colors |

With six parts, make `--row` a little smaller so all six fit on a phone screen.

## How it works for each visitor

- Finger, mouse wheel and keyboard: scrolling down opens it, scrolling up closes it. The same scroll spot always shows the same picture.
- The page never traps the visitor. After the last part opens, the page keeps scrolling.
- No JavaScript: the parts sit pulled apart with their labels, as a plain list.
- Less motion: the same plain list. Nothing sticks and nothing moves. The script checks for this. Keep that check.

## Rules

- Phone first. Nothing may depend on hovering.
- Words stay real text, never inside a picture.
- Every photo has alt text.
- If the device asks for less motion, the effect holds still and still shows everything. Keep that part of the code.
- The page reads fine with JavaScript off. Keep that part too.
- Never add a library, a package or a link to a file on another website.

## Check before you say it is done

1. It works when the page is opened by double-click, with no server.
2. When closed, the parts look like the real product, not like a pile.
3. When open, every label is next to its own part and nothing is cut off at 390 pixels wide.
4. Scroll down and back up three times. It never jumps.
5. The section before it and the section after it are still easy to reach.
6. No sample art or sample words from the demo are left on the page.

Then show it to someone on a phone. If they have to be told what to do, make it simpler.

## Taking it out

Remove the effect's HTML, its CSS block and its JavaScript. Put one plain photo or a plain list back. An effect is a choice, not a requirement.

## Credits

- The effect name comes from Charles Liu's video "10 website effects AI won't add unless you NAME them".
- The scroll method (a sticky stage, one progress number, a still frame when motion is off) follows the approach described in the `scroll-scrubbed-visual-sequence` skill in MengTo/Skills, MIT License.
- Code and sample art: Daniel on Purpose web effects, MIT License.
