# House of Manvik — Website Draft 2

Responsive static website for House of Manvik — Stays & Hospitality. This draft preserves the previous layout and updates only the requested brand mark, brand lockup, apartment gallery experience, and section order. The standalone Our Photos section has been removed; Book Your Stay now follows the two apartment cards.

## Open the site
1. Extract this ZIP.
2. Open `index.html` in Chrome, Safari, or Edge. No build step is required.
3. For development, open this folder in VS Code and use Live Server if desired.

## Images
- `images/demo/` contains temporary sample images used in the hero, apartment cards, booking cards and interactive galleries.
- Replace the demo images with your final photos later, keeping the filenames or updating the `src` paths and gallery arrays in `index.html`.
- `images/flat-1/` and `images/flat-2/` contain the supplied property photographs.

## Gallery interaction
The apartment gallery auto-advances smoothly, pauses while hovered, supports touch swipes and keyboard arrows, and skips multiple photos on a fast swipe/trackpad scroll.

## Mobile preview
Open Chrome DevTools (`Cmd + Option + I` on Mac), then toggle the device toolbar (`Cmd + Shift + M`). Choose an iPhone or Android preset.

## Booking and location
The Balcony Edition and Classic Edition cards link to the Airbnb listing URLs supplied by the owner. The map and directions buttons use the supplied coordinates (22.757887, 75.916992).


Photo update: the hero, apartment cards, Airbnb booking cards, and apartment galleries now use the actual photos in `images/flat-1/` and `images/flat-2/`. The temporary `images/demo/` folder has been removed.
