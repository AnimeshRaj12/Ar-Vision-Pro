# AR Vision Pro

Based on the VR-X: NeoView project.

## Put it online
1. Create a new GitHub repository.
2. Add these files with GitHub Desktop (the website upload stops at 25 MB per file).
3. In Settings > Pages, set Source to "GitHub Actions".
4. Push to `main`, then open the address shown in the Actions tab.

## Credits

- **Walk nature places:** scanned plant, rock and prop models and ground textures from [Poly Haven](https://polyhaven.com) (CC0).
- **Walk courtyard:** Sponza by Frank Meinl, Crytek (CC BY 3.0), from the [Khronos glTF Sample Assets](https://github.com/KhronosGroup/glTF-Sample-Assets/tree/main/Models/Sponza).

- **360° environments:** [Poly Haven](https://polyhaven.com) (CC0): mossy_forest, blue_grotto, secluded_beach, lago_disola, snowy_forest_path_01, rogland_clear_night, pizzo_pernice and lakeside. Each is resized to 4096×2048.
- **Nature films:** from Wikimedia Commons, re-encoded to 1080p H.264. The first 150 seconds of each are used.

| Film | Author | Licence |
|---|---|---|
| Whitewater Falls | Paul King (Nature In 4K) | CC BY 3.0 |
| Northern Lights | Naztronomy | CC BY 3.0 |
| Swiss Alps · Piz Neir | Capricorn4049 | CC BY-SA 4.0 |
| Brúarfoss, Iceland | Polfux | CC BY-SA 4.0 |
| Seals of Rauðisandur | Giles Laurent | CC BY-SA 4.0 |
| Kalaloch Beach waves | Joe Mabel | CC BY-SA 4.0 |
| Sunset at Pantai Kukup | Joaquim Baeta | CC BY 4.0 |

Source links are in `public/media/nature/playlist.json`. Cinema shows each film's author and licence while it plays.

## Performance

- **Skies and planet surface:** the sky shaders are rendered once into a cube map, and animated skies refresh one face per frame. The planet's surface is baked into a texture. Each frame only samples these images, so it does very little work.
- **Render resolution:** this is automatic. It starts at the screen's full sharpness (3× on iPhones) and steps down if the frame rate drops below 50 fps. It steps back up when there's headroom. The current value is shown in Widgets and in JARVIS's SYS panel.
- **Hand tracking:** this runs in a Web Worker (MediaPipe, on the GPU), so it never stalls a frame.

## Files

- `start.bat` / `start.sh`: one-click start (installs on the first run). `.env`: your settings and API key (see `.env.example`).
- `docs/images/`: the screenshots in this README.
- `server.js`: the HTTPS server. It handles:
  - the self-signed certificate
  - signalling for the live view and PC Screen
  - PC control: mouse and keys through Windows' own functions, only while it's allowed
  - JARVIS, which calls Claude with your API key (official Anthropic SDK) or through the Claude Code CLI
- `public/app.js`: the engine. It handles the camera, head tracking, follow mode, stereo rendering, the immersion portal, automatic resolution and the app launcher.
- `public/js/ui.js`: glass panels, buttons, the pointer (gaze or hand), window moving, toasts and UI sounds.
- `public/js/hands.js` and `hand-worker.js`: hand tracking, pinch detection and the hand skeleton.
- `public/js/jarvis.js`: JARVIS's voice, commands, scan and tasks.
- `public/js/jarvis-hud.js`: the slide-in notification.
- `public/js/hud-frame.js`: the HUD visor frame (JARVIS and Repulsor Strike).
- `public/js/scan-labels.js`: the labels pinned on scanned objects.
- `public/js/environments.js`: the photo environments and the procedural ones (with the baked sky and planet).
- `public/js/arena3d.js`: the Walk worlds as walkable environments inside NeoView (used by Repulsor Strike).
- `public/js/arc/arc-models.js`: ARC's models, catalog and looks, bundled from ARC's source. `public/textures/` and `public/geo/` hold ARC's planet textures and country outlines.
- `public/assets/env/`: the 360° photos and their thumbnails.
- `public/media/nature/`: the nature films and `playlist.json`.
- `public/js/home.js`: the Home launcher and the Dock.
- `public/js/apps/`: one file per app.
- `public/desktop.html` and `desktop.js`: the PC page that shares the screen.
- `public/js/icons.js`: the line icons used everywhere (vectors, so they stay crisp).
- `public/assets/hud/`: JARVIS artwork, generated with Codex, including the HUD visor frames `frame-redblue.jpg` and `frame-blue.jpg`.
- `public/vendor/fonts/`: Orbitron and Rajdhani for the HUD (SIL Open Font License).
- `public/vendor/`: local copies of three.js and MediaPipe Tasks Vision (with the hand model), so the page needs no internet.

Add `?debug` to the URL to expose the app as `window.__neo`, for automated tests.
