# Digital Desktop of Memories

A playful Windows XP desktop in the browser: open the apps, drag the windows, and try to catch the Steam icon.

**[Open the desktop](https://wauxi.github.io/Windows/)** (made for a computer screen, not for phones)

![A Windows XP style desktop with scattered icons](screenshots/desktop.jpg)

## What to try

- **Steam** runs away from your cursor
- **Maps** lets you swipe through fictional places and save the ones you like
- **Media Player** is an old TV that plays YouTube or your own MP4 files
- **Photos** is a photo booth with stickers (asks for camera access)
- **Minesweeper** and **Winamp** work as you remember them

## What was made for this project

The desktop itself is original: scattered icons, the runaway icon, windows that open and drag, error messages, and launching every app inside one page. The code is in [`modules/`](modules). Maps is also an original app, in [`apps/cards/`](apps/cards).

The other apps are open-source projects built into the desktop:

| App | Original project |
|---|---|
| Media Player | [CRT TV Simulator](https://github.com/the-daniele/televisions) by @the-daniele |
| Photos | [Photobooth Webapp](https://github.com/nasha-wanich/photobooth-webapp) by @nasha-wanich |
| Minesweeper | [Minesweeper JS](https://github.com/urluur/minesweeper-js) by @urluur |
| Winamp | [Webamp](https://github.com/captbaritone/webamp) by @captbaritone |

Window styles are based on XP.css. Third-party code stays under the licenses of its authors.

## Run locally

Plain HTML, CSS and JavaScript, no build step:

```bash
git clone https://github.com/wauxi/Windows.git
cd Windows
python3 -m http.server 8000
```

Then open `http://localhost:8000`.
