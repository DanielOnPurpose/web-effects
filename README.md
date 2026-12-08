# Web effects

Ten website effects, each one its own skill for Claude Code or Codex.

Each skill adds one effect to a plain HTML and CSS website. Plain HTML, CSS and a little JavaScript. No libraries. No installs. No links to other websites. Every effect works on a phone, with JavaScript turned off and with motion turned off on the device.

They are built for small business sites, where the photos are real and the page has to work on a phone first.

## The ten skills

| Skill | What it does | Good for |
| --- | --- | --- |
| `exploded-view` | Scroll, and one product pulls apart into named parts | A sandwich, a gift basket, anything with layers |
| `before-after-hero` | Drag a line across two photos of the same job | Lawn care, detailing, cleaning, hair |
| `liquid-distortion` | The photo ripples like water where you point or tap | Food, flowers, fresh paint |
| `venom-button` | Goo stretches from the button toward the mouse | The one main button on a bold site |
| `spiral-gallery` | Small photos spiral around the headline and turn as you scroll | Flowers, cakes, nails, plants |
| `particle-portrait` | A photo made of dots that scatter and come back | The owner, or one product |
| `image-accordion` | Tap one photo and the others squeeze to make room | 3 to 6 services or menu groups |
| `ascii-animation` | A short video drawn with letters | One clear movement |
| `parallax-3d` | A flat photo feels deep as you move or scroll | One photo with a clear front and back |
| `dither-explosion` | A photo made of tiny squares that burst when you touch it | A sign, a product, a flower |

Each skill folder holds a `SKILL.md` (the instructions), a `demo.html` you can open by double-click, and the sample art the demo needs. Three of them (particle portrait, ASCII animation and dither explosion) also hold a dot maker page that turns your photo or video into the small data file they need. It runs in your browser. Your photo never leaves your computer.

They were tested in Chrome. Look at the liquid distortion and the venom button in Safari or on an iPhone before you rely on them.

## Check it before you install it

A skill is a set of instructions your AI will follow. Before you install any skill, paste its link into Claude or Codex and ask it to read every file and tell you what the skill does, who made it, and whether it runs anything.

## Install one in Claude Code

Copy the skill's folder into `~/.claude/skills/`. From a terminal:

```bash
git clone https://github.com/DanielOnPurpose/web-effects.git
cp -R web-effects/skills/before-after-hero ~/.claude/skills/
```

Swap `before-after-hero` for the skill you want. Then start a new Claude Code session.

## Install one in Codex

Copy the link to the skill's folder, like this one:

`https://github.com/DanielOnPurpose/web-effects/tree/main/skills/before-after-hero`

Then ask Codex: `Install this skill so I can use it in Codex: [PASTE THE LINK]`. If the skill does not show up, close Codex and open it again.

## Use it

Ask for one effect by name and say which photos to use. For example:

- `Add a before and after hero to my site. My photos are images/yard-before.jpg and images/yard-after.jpg.`
- `Turn my services section into an image accordion.`

Each skill tells the AI to:

- add one effect to a page, not ten
- check that the effect fits the business first
- use only real photos that are already in your project
- follow your project's own rules (`AGENTS.md`, `CLAUDE.md`) if the two do not agree

The art in the demos is sample art, and the businesses and phone numbers are made up. Do not use them on a real site.

## Credits

- The ten effect names come from Charles Liu's video "10 website effects AI won't add unless you NAME them".
- The scroll method in `exploded-view` follows the approach described in the `scroll-scrubbed-visual-sequence` skill in MengTo/Skills, MIT License.

## License

MIT. See `LICENSE`.
