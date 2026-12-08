# The dot maker

Three web effects are drawn from a small data file: the particle portrait, the dither explosion and the ASCII animation. The dot maker makes that file from a real photo or video.

The page: `dot-maker.html`, in this folder.

It is a web page. It runs in the browser. The photo never leaves the computer.

## Why a data file

A page that is opened by double-click is not allowed to read the dots of a photo file. The browser blocks it. So the dots are read one time, in the dot maker, and saved as a small file the site can always read.

## Steps

1. Open the dot maker for the person you are helping. On a Mac, run `open` with the path to `dot-maker.html`. On Windows, run `start ""` with the path. If you cannot open it, copy the page into the project folder, ask them to double-click it, and remove the copy as soon as the data file is saved. The dot maker must not go live with the site.
2. Walk them through it, one step at a time:
   - Step 1: pick the effect.
   - Step 2: choose the photo. For the ASCII animation, choose the video.
   - Step 3: look at the preview. Move Detail and Contrast until the subject is easy to recognize.
   - Step 4: press the download button.
3. The file lands in the Downloads folder. Its name is `portrait-data.js`, `dither-data.js` or `ascii-data.js`. Move it into the site folder, next to the page that uses it. Ask before you move a file.
4. Load it before the script that holds the effect, at the end of the page:

   `<script src="portrait-data.js" defer></script>`
   `<script src="effects.js" defer></script>`

5. If the photo changes, make a new data file. Never edit the data by hand. Never write the data yourself by guessing what the photo looks like.

## The one box that matters

"Dots stand for the dark parts" decides which way round the picture is.

- Box off: the dots are the light parts. Draw light dots on a dark background.
- Box on: the dots are the dark parts. Draw dark dots on a light background.

If the colors on the site are the wrong way round, the picture looks like a film negative. Fix the colors or remake the file. Do not leave it.

## Getting a good file

- A clear subject on a plain background beats a busy photo every time.
- More detail is not better. Past about 90 across, a phone has too many dots to move smoothly.
- For a video, pick 2 to 4 seconds of one clear movement, with the camera held still. If the video will not open, save it as an MP4 and try again.
- If the subject cannot be recognized in the preview, it will not be recognized on the site. Try a simpler photo, or pick a different effect.
