---
name: particle-portrait
description: Add a particle portrait to a plain HTML and CSS website. A photo drawn with round dots that fly in once and scatter away from the pointer or a finger, then come back. Use when someone asks for a particle portrait, a photo made of dots, a dot or particle image effect, or a striking way to introduce the owner or one product. No libraries. Ships with a dot maker page that turns the real photo into the data file. Works on a phone, with JavaScript off and with motion turned off.
---

# Particle portrait

A photo drawn with round dots. The dots fly in and make the picture one time. When the visitor moves through them, they scatter and come back.

Plain HTML, CSS and a little JavaScript. No libraries, no installs, no links to other websites. It works on a phone and when the page is opened by double-click.

The working code is `demo.html` in this folder. Open it in a browser to try it.

## Before you add it

1. Read the project's own rules first: `AGENTS.md`, `CLAUDE.md`, a style guide, whatever the project has. If they and this skill do not agree, the project wins. Say where they do not agree.
2. One effect on a page. If more are asked for, add this one, let the person look at it, then ask again.
3. Check that the photo is already in the project. If it is not, stop and say which photo is needed. Never put the sample art or the sample data file from this skill on a real site. Never make a photo up.
4. This effect needs a data file made from the real photo. Read [dot-maker.md](dot-maker.md) before you start.

## Use it when

- The page introduces one person, usually the owner, or shows one product with a clear shape.

## Do not use it when

- It is a group photo or the background is busy. Nobody will be able to tell who it is.
- The person has not said it is OK to put their photo on the site.
- The page needs to show what the person really looks like. Dots are a style. Keep a normal photo for that.

## What you need

- One real photo. A plain background helps a lot.
- The data file `portrait-data.js`, made from that photo with the dot maker in this folder.

## Add it

1. Make the data file first. In the dot maker, pick Particle portrait.
2. Open `demo.html`. Copy only the three marked parts: `EFFECT HTML`, `EFFECT CSS` and `EFFECT JS`. Leave the rest of the demo page behind.
3. Put the CSS in the site's stylesheet. Put the JavaScript in the site's script file, or in a new `effects.js` loaded once before `</body>` with `<script src="effects.js" defer></script>`. If the project has its own rule for where code goes, follow that.
4. Put the HTML where the photo goes. The real `<img>` stays. It is what shows if the script or the data file is missing, and its alt text is what a screen reader reads.
5. Load the data file before the effect's script: `<script src="portrait-data.js" defer></script>` goes above the script that holds the effect.
6. Set `--pp-dot` and `--pp-bg` from the site's own colors. Match them to the dot maker's box: dark dots on a light background if the box was ticked, light dots on a dark background if it was not.

## Settings

These are in `LOOK` at the top of the script.

| What | Name | Starts at |
| --- | --- | --- |
| Cells weaker than this get no dot | `floor` | `0.12` |
| How close the pointer has to be, in pixels | `reach` | `80` |
| How hard the pointer pushes | `push` | `2.4` |
| How fast a dot goes home | `spring` | `0.06` |
| How soon it settles | `drag` | `0.82` |
| Dots fly in the first time | `gather` | `true` |

## How it works for each visitor

- Everyone: the dots fly in one time, when the picture comes on screen.
- Mouse: the dots move away from the pointer and come back.
- Finger: a tap or a sideways drag pushes the dots. A finger can still scroll the page.
- No JavaScript, or no data file: the real photo.
- Less motion: the dots are drawn once and sit still.

## Rules

- Phone first. Nothing may depend on hovering.
- Words stay real text, never inside a picture.
- The real photo stays in the HTML with alt text, even when dots are drawn over it.
- If the device asks for less motion, the effect holds still and still shows everything. Keep that part of the code.
- The page reads fine with JavaScript off. Keep that part too.
- Never add a library, a package or a link to a file on another website. Never write the data file by hand.

## Check before you say it is done

1. It works when the page is opened by double-click, with no server.
2. Hold the phone at arm's length. Can you tell who or what it is? If not, remake the file with a simpler photo or more contrast, or use a normal photo.
3. The picture is not a film negative. See the box in [dot-maker.md](dot-maker.md).
4. On a phone, the dots move smoothly. If they do not, remake the file with less detail.
5. Take the data file away for a moment. The real photo shows.
6. No sample art, sample data or sample words from the demo are left on the page, and `dot-maker.html` is not in the site folder.

## Taking it out

Remove the effect's HTML, its CSS block, its JavaScript and the data file. Keep the real photo as a plain photo. An effect is a choice, not a requirement.

## Credits

- The effect name comes from Charles Liu's video "10 website effects AI won't add unless you NAME them".
- Code, dot maker and sample art: Daniel on Purpose web effects, MIT License.
