# Assets and source material

The bundled artwork was copied from [Neconyan at 6e0269d0](https://github.com/platberlitz/Neconyan/tree/6e0269d0), reviewed on 21 October 2026. Screenshot sources and capture dates are recorded separately below.

## Screenshots

I captured these screenshots on 27 November 2026 from the `chore/release-1.6.0` branch of Neconyan. Its app code matched [Neconyan at 73555b9c](https://github.com/platberlitz/Neconyan/tree/73555b9c888a11d32519b179e56c860b89ec6cff), the 1.6.0 staging candidate, when I took the first set. Later that day I retook the Simple Mode chat and Author's Note, Agents, Device sync, Scratchpad and desktop Meower images from the same branch after it gained a Conversation save fix, which doesn't change how any of these screens look. The retakes show controls that the first set had cut off or covered. Home, Roleplay, Catelier, Conversation, Meower, Story Mode, Notebooks, Scratchpad, Agents, Proofreader, Device sync and three Simple Mode views each have a desktop and phone image. There's also a phone shot of the open workspace menu. The app README uses identical copies, plus three Simple Mode images the handbook doesn't show (`desktop-simple-ask.webp`, `phone-simple-ask.webp` and `phone-simple-menu.webp`).

I kept this set for [Neconyan 1.6.1](https://github.com/platberlitz/Neconyan/releases/tag/v1.6.1), released at [874001fc](https://github.com/platberlitz/Neconyan/tree/874001fc227c2fa71d00fe2e14dd245da67b51c3), checked on 29 November 2026, apart from the Agents and Scratchpad images. I retook those four on 29 November 2026 from Neconyan's staging branch at [5e5b1ce4](https://github.com/platberlitz/Neconyan/tree/5e5b1ce4e8d9aafaae9c4d20c216394e830a9373), which matched 1.6.1. They showed 49 agents with a Randomisers type, and Scratchpad without the Dictate and Talk mode buttons, which 1.6.1 turns off by default. I used a fresh disposable data root with the same demonstration chat, persona and round table, and kept the framing of the 1.6.0 shots.

For [Neconyan 1.6.2](https://github.com/platberlitz/Neconyan/releases/tag/v1.6.2), released at [`add3940d`](https://github.com/platberlitz/Neconyan/tree/add3940d5a050cac286642d84f200fa59e2648e8), I kept the earlier workspace and Scratchpad images and retook the four Agents and Catelier images (`desktop-agents.webp`, `phone-agents.webp`, `desktop-catelier.webp` and `phone-catelier.webp`) on 4 December 2026 from Neconyan's staging branch at [`29c67f19`](https://github.com/platberlitz/Neconyan/tree/29c67f194018ae0ce3f5478b03c675e28439e4dc), whose UI code matches `add3940d` unchanged. The Agents images now show the 1.6.2 three-tab workspace (**My agents**, **Library**, **Connections & defaults**), the 8 fresh-account starter agents (Memory Shard switched on and 7 switched-off helpers) and the updated type filters and **More tools**. The Catelier images show Mara Fenwick's dossier, the 6 selected **Fields to create**, **Ask questions first**, the new **Reference context** controls (**Web search**, **Add reference lorebooks** and **Include active global lorebooks**) and **Convert dossier to card**. Every image is identical to the app README copy.

The captures use a disposable data root with demonstration data only: Calico Dark with its default accent and no Accent Profile overrides, **Panel opacity** set to 100% so panels are solid and opaque (formerly called '0% Background visibility'), the bundled Miso, Taro and Nori cards, the 8 fresh-account starter agents, Mara Fenwick's staged character dossier and staged chats, posts, notes and a Scratchpad round table. No personal account data was used. The Simple Mode chat and Author's Note images, both Scratchpad images and the 1.6.2 Agents captures run against a small local test service with a dummy model so connected states and counts match a configured profile, while the other views have no model connected so their composer shows **Connect**. The Proofreader example runs the real Agent workflow against a local test service returning a fixed sample response through a connection profile called 'Demonstration response'. I switched that Agent off again before the other captures. No external model requests were made.

I used headless Playwright with Chromium at 1280x900 with a pixel ratio of 1 for desktop (saving 1280x900 pixels), and 393x852 with touch and mobile emulation enabled (`hasTouch` and `isMobile`) at a pixel ratio of 1.5 for phone viewport-only captures (saving 590x1278 pixels, never full-page), with reduced motion on. These are headless Chromium viewport captures, not physical-phone or Safari captures. I converted the PNG previews to WebP via `ffmpeg` (`libwebp`, quality 80, compression level 6) without resizing or compositing interface elements.

### Litterbox preview for 1.7.0

I added `desktop-litterbox.webp` (1280×900) and `phone-litterbox.webp` (393×852) from the Calico demonstration captures for [Neconyan #1336](https://github.com/platberlitz/Neconyan/pull/1336), reviewed on 24 December 2026. Both show seven items including 'Cosy evenings', 'Old maps' and 'Harbour town', with the timer at 30 days. I converted the original PNGs to WebP at their original sizes. These two are separate from the 1.6.x set above.

## Assistant artwork

The nine portraits under `docs/assets/images/icons/` come from `public/img/neconyan/assistant-icons/`.

The nine illustrations under `docs/assets/images/guides/` come from `public/img/neconyan/tour/`:

- Miso: `tour-07-miso-home`, in male, female and neutral variants.
- Taro: `tour-05-taro-agents`, in male, female and neutral variants.
- Nori: `tour-04-nori-lorebooks`, in male, female and neutral variants.

The logo comes from `public/img/neconyan/cat-head.webp`. The favicon comes from `public/img/neconyan-icon-192.png`. Character identities and personalities follow Neconyan’s assistant design document. These original bundled assets are distributed with the application’s AGPL-3.0 licence.

## Fonts

The fonts are served by the site itself:

- **Nunito**, by Vernon Adams, Cyreal and Jacques Le Bailly. Source: Neconyan’s `public/webfonts/Nunito/`. Licence: `docs/assets/fonts/Nunito-OFL.txt`.
- **Fredoka One**, by Milena Brandão. Source: Neconyan’s `public/webfonts/FredokaOne/`. Licence: `docs/assets/fonts/FredokaOne-OFL.txt`.

Both use the SIL Open Font Licence. The copied notices are authoritative for copyright and reserved names.

## Site dependencies

- [Material for MkDocs](https://github.com/squidfunk/mkdocs-material), by Martin Donath, uses the MIT licence.
- [MkDocs](https://github.com/mkdocs/mkdocs) uses the BSD licence.
- [PyMdown Extensions](https://github.com/facelessuser/pymdown-extensions), by Isaac Muse, uses the MIT licence.
- [Playwright](https://github.com/microsoft/playwright) is used for verification under Apache-2.0.

Dependencies retain the notices shipped in their packages. The root `LICENSE` covers the handbook’s original code and writing. Bundled Neconyan tools keep their original authors and licences; see the application’s [attribution table](https://github.com/platberlitz/Neconyan/blob/6e0269d0/docs/neconyan-native-tools.md).

## Macro reference and extension example

The macro snapshot contains public definitions from Neconyan and its included tools. Editorial notes correct misleading descriptions and keep examples readable. Runtime checks use a separate test account and make no model requests.

The Scene Note starter is part of this handbook. Its source and AGPL-3.0 licence are included together in the download.
