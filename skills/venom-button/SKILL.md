---
name: venom-button
description: Add a venom button (a gooey button) to a plain HTML and CSS website. Goo stretches out of the main button toward the mouse and snaps back. Use when someone asks for a venom button, a gooey, sticky or liquid button, or a bold, playful main call to action like Call now or Order ahead. No libraries. On a phone it is a normal button that squishes when pressed.
---

# Venom button

A button with goo in it. When the mouse comes near, the goo stretches out toward the pointer. When the mouse moves away, it lets go and snaps back.

Plain HTML, CSS and a little JavaScript. No libraries, no installs, no links to other websites. It works on a phone and when the page is opened by double-click.

The working code is `demo.html` in this folder. Open it in a browser to try it.

## Before you add it

1. Read the project's own rules first: `AGENTS.md`, `CLAUDE.md`, a style guide, whatever the project has. If they and this skill do not agree, the project wins. Say where they do not agree.
2. One effect on a page. If more are asked for, add this one, let the person look at it, then ask again.

## Use it when

- The page has one main button, like Call now or Order ahead, and the brand is bold or playful.

## Do not use it when

- The business is quiet or formal. Say so and keep a plain button.
- There would be two of them on one page. One venom button, on the one thing that matters most.

## What you need

- The words on the button. They say exactly what happens, like `Call (555) 555-0100` or `Get directions`.
- Where the button goes: a `tel:` link, a maps link or a page.

## Add it

1. Open `demo.html`. Copy only the three marked parts: `EFFECT HTML`, `EFFECT CSS` and `EFFECT JS`. Leave the rest of the demo page behind.
2. Put the CSS in the site's stylesheet. Put the JavaScript in the site's script file, or in a new `effects.js` loaded once before `</body>` with `<script src="effects.js" defer></script>`. If the project has its own rule for where code goes, follow that.
3. Put the HTML where the button goes. It has two parts: the `<span class="venom">` and a small `<svg>` with the filter in it. Keep both. The `<svg>` goes on the page one time.
4. The real link or button stays. It is the `venom-btn` inside. Change its words and its `href`.
5. Set `--venom-color` and `--venom-text` from the site's own colors. The words must be easy to read on the button color.
6. On a laptop, leave about 150 pixels of clear space around the button. The goo reaches that far and should not cover words.

## Settings

| What | Where | Starts at |
| --- | --- | --- |
| How close the mouse must be, in pixels | `REACH` in the script | `150` |
| How far the tip of the goo can go | `STRETCH` in the script | `115` |
| How snappy it is | `SPRING` in the script | `0.16` |
| How fast it settles | `DRAG` in the script | `0.74` |
| Room kept around the button for the goo | `--venom-room` on `.venom` | `170px` |

Keep `--venom-room` at least 45 pixels bigger than `STRETCH`, or the goo stops short. On phones and narrow windows the stylesheet sets the room to almost nothing, so there is no goo there and the page cannot scroll sideways.

## How it works for each visitor

- Mouse: the goo reaches for the pointer.
- Finger: there is no pointer to chase, so the button squishes when it is pressed. It is a normal button.
- Keyboard: Tab puts a ring on it. Enter uses it.
- No JavaScript: a normal button.
- Less motion: a normal button. No goo and no squish.

## Rules

- Phone first. Nothing may depend on hovering.
- The button words stay real text.
- If the device asks for less motion, the effect holds still. Keep that part of the code.
- The page works fine with JavaScript off. Keep that part too.
- Never add a library, a package or a link to a file on another website.

## Check before you say it is done

1. It works when the page is opened by double-click, with no server.
2. The button still does its job. A phone number still taps to call.
3. The goo never covers the headline or other words.
4. The page does not scroll sideways at 390 pixels wide or on a laptop. If it does, the button is too close to the right edge. Move it, or make `--venom-room` and `STRETCH` smaller.
5. The button has a ring when you reach it with the Tab key.
6. Look at it in Safari or on an iPhone too. It leans on an SVG filter. If the goo does not show there, it must still be a normal button.
7. No sample words or made-up phone numbers from the demo are left on the page.

## Taking it out

Remove the `<span class="venom">` wrapper and the `<svg>`, its CSS block and its JavaScript. Keep the link inside as a plain button. An effect is a choice, not a requirement.

## Credits

- The effect name comes from Charles Liu's video "10 website effects AI won't add unless you NAME them".
- Code: Daniel on Purpose web effects, MIT License.
