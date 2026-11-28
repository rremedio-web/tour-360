# Tour 360

A 360° virtual tour of a country house: look around three rooms, open notes on the things in them, and walk from room to room.

**Live:** https://webtour360.netlify.app/

## Stack

- React 19 (plain JavaScript)
- Three.js for the 360° view
- Vite, plain CSS
- GitHub Actions runs lint (oxlint) and the build on every push to `main`

## Run it

```bash
npm install
npm run dev
```

Then open the local address Vite prints.

## Design

| Phone (390 px) | Desktop (1440 px) |
|---|---|
| ![Phone design](docs/design/phone-390.jpg) | ![Desktop design](docs/design/desktop-1440.jpg) |

## How it works

**State lives in `App`.** Two pieces of state drive everything:

- `roomId`: which room you're in.
- `hotspotId`: which note is open, or `null`.

The room list, the note buttons, the note panel and the 3D view all read from these, so the 3D markers and the buttons always agree. Clicking a marker or a button calls the same `openHotspot` function.

**The 3D view (`PanoramaViewer`) is three effects**, each owning one thing and listing only what it reads:

1. Renderer, camera, controls, render loop and resize observer: built once (`[]`). Refs pass the scene, camera and renderer to the other two effects.
2. The sphere with the room's photo: rebuilt only when the photo changes (`[image]`).
3. Markers and click handling: rebuilt when the room's hotspots or the open note change (`[hotspots, onHotspotClick, openHotspotId]`).

Each effect's cleanup removes what it added and frees GPU memory. `openHotspot` and `changeRoom` are wrapped in `useCallback`, so opening a note doesn't rebuild the 3D view. A click only counts as a click if the pointer moved less than 6 px, so dragging to look around never opens a note by accident.

**Accessibility:** every marker also exists as a real button, so the tour works with a keyboard. Closing a note returns focus to whatever opened it.

## How AI was used

This is a learning project. I used Claude as a tutor.

- I wrote the React code by hand, with the tutor explaining concepts and reviewing my code. When I got stuck, the tutor sometimes showed me a line, and I explained it back before moving on.
- The tutor gave me the Three.js setup lines in my own variable names. I typed them and can explain what each part does.
- Claude wrote the CSS and the tour data (`src/data/rooms.js`: rooms, note titles and texts).
- Claude made the design mockups (with Claude Design), the marker images and the favicon.
- Claude drafted this README from my outline.

## Credits

The three panoramas are by Greg Zaal, from [Poly Haven](https://polyhaven.com/license) (CC0), resized for phones:

- [Lythwood Lounge](https://polyhaven.com/a/lythwood_lounge)
- [Lythwood Room](https://polyhaven.com/a/lythwood_room)
- [Lythwood Terrace](https://polyhaven.com/a/lythwood_terrace)
