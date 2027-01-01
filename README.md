# Blood Politics

Browser-based desktop fighting game prototype.

## Current state

The prototype has three screens:

- **Main menu:** historical portrait collage, the Blood Politics title and one "Играть" button.
- **Character selection:** separate Player and Bot columns with 16 historical photo portraits. The two selections are independent, so the same fighter can be chosen on both sides.
- **Arena:** an original pixel-art interpretation of the Oval Office, with a playable test scene and furniture platforms.

## Arena test controls

- `A` / `D` — move left and right.
- `Space` — jump. The test object can land on the sofas, chairs, desk and tables.
- Left mouse button — perform a test punch. A nearby dummy reacts to a hit.
- `Esc` — open or close the battle pause menu. The mouse cursor appears while paused and is hidden during active play.

The red and blue pixel objects are temporary test dummies, not the final historical-character sprites or bot AI.

On the character-selection screen, `Esc` opens a separate menu with "Вернуться" and "Выйти в меню".

## Run locally

Open `index.html` in a desktop browser. No build tools or dependencies are required. Historical portraits are loaded from Wikimedia Commons; the arena art is stored locally in `assets/oval-office-pixel.webp`.

## Publish with GitHub Pages

1. Open the repository settings on GitHub.
2. Go to **Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch `main` and folder `/ (root)`, then save.

## Image sources

See [ATTRIBUTION.md](./ATTRIBUTION.md) for credits and licence notes for menu and fighter-selection photographs, plus the original generated arena art.
