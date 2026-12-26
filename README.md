# Safecracker 1932

Crack a safe by feel. Turn the dial, listen for the gates, and get out before the night watchman finishes his round.

**Live site:** https://vadym-rogynskyi.github.io/safecracker-1932/

![Screenshot of Safecracker 1932](cover.jpg)

## What it does

- Rotating combination dial with drag, scroll and keys
- Sound and vibration cues that get subtler each job
- Six safes with their own tricks
- Stethoscope trace that draws what you hear
- Timer, tools and takings

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.
