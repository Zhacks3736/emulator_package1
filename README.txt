# EmulatorJS Package

## How to use:
1. Place your ROM files inside the `roms/` folder (example: `roms/mygame.gba`).
2. Open `index.html` and update the line:
   ```js
   EJS_gameUrl = "roms/mygame.gba";
   ```
   to match your ROM filename.
3. Change `EJS_core` to match your system (gba, nes, snes, n64, etc.).
4. Upload this folder to GitHub Pages, Netlify, or Vercel.
5. Embed the public link into Google Sites with an iframe.

Example iframe for Google Sites:
```html
<iframe src="https://yourname.github.io/emulator_package/index.html" 
        width="960" height="720" frameborder="0" allowfullscreen></iframe>
```

⚠️ Only use ROMs you legally own.
