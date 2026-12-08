---
name: ascii-animation
description: Add an ASCII animation to a plain HTML and CSS website. A short video drawn with letters and symbols plays once when it comes on screen, then stops; pointing, tapping or its button plays it again. Use when someone asks for ASCII art, a video made of letters, a text-art or retro terminal animation, or a playful way to show one movement like a tortilla press or a mixer. No libraries. Ships with a dot maker page that turns the real video into the data file. Works on a phone, with JavaScript off and with motion turned off.
---

# ASCII animation

A short video drawn with letters and symbols. It plays one time when the visitor gets to it, then stops. Pointing at it, tapping it or pressing its button plays it again.

Plain HTML, CSS and a little JavaScript. No libraries, no installs, no links to other websites. It works on a phone and when the page is opened by double-click.

The working code is `demo.html` in this folder. Open it in a browser to try it.

## Before you add it

1. Read the project's own rules first: `AGENTS.md`, `CLAUDE.md`, a style guide, whatever the project has. If they and this skill do not agree, the project wins. Say where they do not agree.
2. One effect on a page. If more are asked for, add this one, let the person look at it, then ask again.
3. Check that the video and the still photo are already in the project. If they are not, stop and say what is needed. Never put the sample art or the sample data file from this skill on a real site. Never make a video or a photo up.
4. This effect needs a data file made from the real video. Read [dot-maker.md](dot-maker.md) before you start.

## Use it when

- There is one clear movement that says what the business does: a tortilla press, a mixer, scissors, a spinning sign.
- The brand is playful, techy or a little retro.

## Do not use it when

- The picture has to carry information. The letters are for looks. Anything the visitor needs to know stays in real text.
- There is no video. A photo still works in the dot maker, but then it is a still picture made of letters, and nothing plays. Say that before you build it.

## What you need

- One video, 2 to 4 seconds, of one movement, with the camera held still and strong light and dark.
- One still photo of the same thing. It is what shows without the script.
- The data file `ascii-data.js`, made from the video with the dot maker in this folder.

## Add it

1. Make the data file first. In the dot maker, pick ASCII animation and choose the video.
2. Open `demo.html`. Copy only the three marked parts: `EFFECT HTML`, `EFFECT CSS` and `EFFECT JS`. Leave the rest of the demo page behind.
3. Put the CSS in the site's stylesheet. Put the JavaScript in the site's script file, or in a new `effects.js` loaded once before `</body>` with `<script src="effects.js" defer></script>`. If the project has its own rule for where code goes, follow that.
4. Put the HTML where it goes. The real `<img>` stays, with alt text that says what the video shows.
5. Keep the Play it again button. It is how a keyboard user plays it, and how anyone plays it when motion is turned off.
6. Load the data file before the effect's script: `<script src="ascii-data.js" defer></script>` goes above the script that holds the effect.
7. Set `--asc-ink` and `--asc-bg` from the site's own colors. Light letters on a dark background if the dot maker's box was not ticked.

## Settings

| What | Where | Starts at |
| --- | --- | --- |
| The letters, from dimmest to brightest | `RAMP` in the script | `" .:-=+*#%@"` |
| Pictures each second | `SPEED` in the script | `12` |
| How many times it runs before it stops | `TIMES` in the script | `2` |

Keep one run under five seconds. The number of pictures, times `TIMES`, divided by `SPEED`, is how many seconds it plays.

## How it works for each visitor

- Everyone: it plays one time when it comes on screen, then rests on the first picture.
- Mouse: pointing at it plays it again.
- Finger: tapping it plays it again.
- Keyboard: the button plays it again.
- No JavaScript, or no data file: the real photo.
- Less motion: it does not play by itself. The button still plays it.

## Rules

- Phone first. Nothing may depend on hovering.
- Words stay real text, never inside a picture.
- The real photo stays in the HTML with alt text, even when letters are drawn over it.
- Nothing moves on its own for more than a moment. No endless loops.
- If the device asks for less motion, the effect holds still and still shows everything. Keep that part of the code.
- The page reads fine with JavaScript off. Keep that part too.
- Never add a library, a package or a link to a file on another website. Never write the data file by hand.

## Check before you say it is done

1. It works when the page is opened by double-click, with no server.
2. The subject can be recognized in the first picture, before anything moves.
3. At 390 pixels wide the letters shrink to fit. If they are too small to read as a picture, remake the file with less detail.
4. It stops by itself. It never loops forever.
5. Take the data file away for a moment. The real photo shows.
6. No sample art, sample data or sample words from the demo are left on the page, and `dot-maker.html` is not in the site folder.

## Taking it out

Remove the effect's HTML, its CSS block, its JavaScript and the data file. Keep the still photo as a plain photo. An effect is a choice, not a requirement.

## Credits

- The effect name comes from Charles Liu's video "10 website effects AI won't add unless you NAME them".
- Code, dot maker and sample art: Daniel on Purpose web effects, MIT License.
