# LeftoverPaint

[English](README.md) | [Thai](README.th.md)

LeftoverPaint is a mobile first home paint logbook prototype. It records which paint or material belongs to each room, including brand, color name, color code, finish, store, color swatch, reference photo, and notes.

Repository: https://github.com/papayiw-git/leftover-paint  
Release: https://github.com/papayiw-git/leftover-paint/releases/tag/v0.1.0

> Status: functional browser prototype plus design directions. `LeftoverPaint App.dc.html` is the working app. `LeftoverPaint.dc.html` is a two direction design board.

## Screenshots

![LeftoverPaint design overview](screenshots/leftover-paint-design-overview.png)

| Room list | Room detail | Edit form |
| --- | --- | --- |
| ![LeftoverPaint room list](screenshots/leftover-paint-app-list.png) | ![LeftoverPaint room detail](screenshots/leftover-paint-room-detail.png) | ![LeftoverPaint edit form](screenshots/leftover-paint-edit-form.png) |

## Deliverables

| File | Purpose | Required to run |
| --- | --- | --- |
| `LeftoverPaint App.dc.html` | Working app prototype with room and household item records, search, detail view, add, edit, and delete. | Yes |
| `LeftoverPaint.dc.html` | Design board with two visual directions: Logbook and Color catalog. | Optional |
| `image-slot.js` | Image slot component used by the working app for reference photo placeholders. | Yes |
| `support.js` | Design Component runtime required by the `.dc.html` files. | Yes |
| `README.md` / `README.th.md` | English and Thai documentation. | No |

## Core Features

- Save room paint records with brand, color name, color code, finish, store, swatch, photo, and notes.
- Save household material records for flooring, tiles, wallpaper, or other repair references.
- Search rooms by room name, brand, color code, or color name.
- Add, edit, and delete entries from the browser prototype.
- Pick a saved color from presets or a color picker.
- Switch between Thai and English, with the language saved in `localStorage`.

## How To Run

1. Keep `LeftoverPaint App.dc.html`, `LeftoverPaint.dc.html`, `image-slot.js`, and `support.js` in the same folder.
2. Open `LeftoverPaint App.dc.html` in a modern browser.
3. The sample room photos use Unsplash URLs, so a network connection is needed to display those sample images.

## Data And Mock Contract

The working app stores room and material records in localStorage under `leftoverpaint.entities.v3`. The language choice is stored under `leftoverpaint.lang`.

`image-slot.js` supports drag and drop image placeholders. In a plain browser, production persistence for uploaded photos should be wired to a real storage layer. The shipped sample photos come from remote image URLs.

Not included yet: onboarding, error page, desktop companion layout, service worker, notifications, account sync, or backend storage.

## License

MIT License. See [LICENSE](LICENSE).
