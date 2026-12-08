---
name: before-after-hero
description: Add a before and after photo slider to a plain HTML and CSS website. The visitor drags a line across two photos of the same job. Use when someone asks for a before and after hero, a compare slider, an image comparison slider, or a way to show finished work like lawn care, detailing, cleaning, painting, hair or repair. No libraries. Works on a phone, with a keyboard and with JavaScript off.
---

# Before and after hero

One photo box with a line down the middle. The visitor drags the line to see the same job before and after.

Plain HTML, CSS and a little JavaScript. No libraries, no installs, no links to other websites. It works on a phone, with a keyboard, and when the page is opened by double-click.

The working code is `demo.html` in this folder. Open it in a browser to try it.

## Before you add it

1. Read the project's own rules first: `AGENTS.md`, `CLAUDE.md`, a style guide, whatever the project has. If they and this skill do not agree, the project wins. Say where they do not agree.
2. One effect on a page. If more are asked for, add this one, let the person look at it, then ask again.
3. Check that the two photos are already in the project. If they are not, stop and say which photos are needed. Never put the sample art from this skill on a real site. Never make a photo up.

## Use it when

- The business changes how something looks: lawn care, detailing, cleaning, painting, hair, repair.
- There are two real photos of the same job, taken from the same spot.

## Do not use it when

- There is only one photo, or the two photos show different jobs or different angles. Say so, and offer one plain photo instead.
- The after photo would have to be made or changed by AI. Both photos are real. AI may fix the light and crop both to the same shape. It may not change the work the photo shows.

## What you need

- Two photos of the same job, from the same spot, cropped to the same shape. Name them so it is clear which is which, like `yard-before.jpg` and `yard-after.jpg`.
- One short caption that says what the job was.

## Add it

1. Open `demo.html`. Copy only the three marked parts: `EFFECT HTML`, `EFFECT CSS` and `EFFECT JS`. Leave the rest of the demo page behind.
2. Put the CSS in the site's stylesheet. Put the JavaScript in the site's script file, or in a new `effects.js` loaded once before `</body>` with `<script src="effects.js" defer></script>`. If the project has its own rule for where code goes, follow that.
3. Put the HTML where the hero photo goes. Keep the headline and the main button outside the photo box, as real text.
4. The after photo comes first in the HTML. The before photo comes second and has the class `ba-before`. Swap in the two real paths.
5. Write alt text for both photos. Say what is different between them.
6. Set `aspect-ratio` on `.ba` to the shape of the two photos.
7. Change the tag colors and the focus ring to the site's own colors.

## Settings

| What | Where | Starts at |
| --- | --- | --- |
| Shape of the photo box | `aspect-ratio` on `.ba` | `16 / 10` |
| Where the line starts | `value` on the `<input>` | `50` |
| How far one arrow key moves the line | `step` on the `<input>` | `2` |
| Words on the two tags | the two `.ba-tag` spans | Before, After |
| Focus ring color | `.ba-range:focus-visible + .ba-line .ba-knob` | `#1E3FE0` |

## How it works for each visitor

- Finger: drag left or right on the photo to move the line. Drag up or down and the page scrolls like normal. That comes from `touch-action: pan-y`. Keep it.
- Mouse: click or drag anywhere on the photo.
- Keyboard: Tab to the round handle, then use the left and right arrow keys. That is the hidden `<input type="range">`. Keep it.
- No JavaScript: the box shows half of each photo. Nothing is broken.
- Less motion: nothing here moves on its own, so there is nothing to turn off.

## Rules

- Phone first. Nothing may depend on hovering.
- Words stay real text, never inside a picture.
- Every photo has alt text.
- The page reads fine with JavaScript off. Keep the hidden slider and the starting value.
- Never add a library, a package or a link to a file on another website.

## Check before you say it is done

1. It works when the page is opened by double-click, with no server.
2. At 390 pixels wide nothing runs off the side, and the handle is big enough for a thumb.
3. The two photos line up. A wall or a fence that is in both photos sits in the same place in both.
4. The Before tag fades out when the line is far left. The After tag fades out when the line is far right.
5. On a phone, a finger that starts on the photo can still scroll the page.
6. The caption says what the job was, and it is true.
7. No sample art, sample words or made-up phone numbers from the demo are left on the page.

Then show it to someone on a phone. If they have to be told what to do, make it simpler.

## Taking it out

Remove the effect's HTML, its CSS block and its JavaScript. Put one plain photo back. An effect is a choice, not a requirement.

## Credits

- The effect name comes from Charles Liu's video "10 website effects AI won't add unless you NAME them".
- Code and sample art: Daniel on Purpose web effects, MIT License.
