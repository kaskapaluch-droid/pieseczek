# Piesek Platformer — Responsive Deploy

Single-file HTML game, responsive with touch controls.

## Preview
Open `index.html` in a browser.
> Mobile: first tap enables audio due to browser policies.

## Deploy

### GitHub Pages
1) New repo → add `index.html` to the root.  
2) Settings → Pages → Deploy from a branch → `main` / `/ (root)`.  
3) Wait for the URL to appear.

### Netlify
Drag the folder onto https://app.netlify.com/drop

### Vercel
Import the folder as a static site or run `vercel deploy`.

## Notes
- Canvas scales to the device width (16:9). Physics run at a fixed logical size.
- Touch controls appear only on touch devices (left/right + jump).
- Audio requires a user interaction on iOS/Android before playing sounds.
