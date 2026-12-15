# What this fork adds

**Based on [VideoHub](https://github.com/TensaikunYT/Videohub) by TensaikunYT and the VideoHub contributors (MIT).** All credit for VideoHub goes to them; this fork only adds the changes below, rebased on the latest upstream.

1. **2K and 4K renders**, a Resolution picker in the render dialog: Full HD (1920×1080), 2K (2560×1440), 4K (3840×2160). The film is drawn sharper at the higher size, not upscaled. Shown for projects whose `render.js` reads `process.env.RES`.
2. **120 fps option** in the FPS picker.
3. **Partial re-render fix**, chunks that were never rendered (or deleted, or a film that got longer) are now rendered too, so a partial render no longer produces a video made of only the patched pieces. The partial option is hidden until the film has a first full render.
4. **macOS double-click launcher**, `Open VideoHub.command` starts VideoHub from Finder.

Files changed: `ui/review/renderbtn.js`, `server/jobs.js`, `Open VideoHub.command`.

## Use 4K in your film
In your project's `render.js`, read the height and scale the page:
```js
const RES = +(process.env.RES || 1080);
const scale = RES / 1080; // pass as deviceScaleFactor to the headless browser
```
