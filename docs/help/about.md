---
title: About these docs
guide: taro
quote: "A guide should help you complete the task you came for. If you're still guessing what to press, it needs fixing."
---

# About these docs

This is the official Neconyan handbook, built with [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/). It covers getting started, everyday writing, helpers and extension development.

## Version and scope

I've reviewed the changed guides for the **unpublished Neconyan 1.7.0 staging candidate** against source [`4d547734`](https://github.com/platberlitz/Neconyan/tree/4d5477344c6390d22f32878fc9549fd300d192a5) on **24 December 2026**. The latest published release is **1.6.2**. Anything marked **1.7.0** is a preview of what's coming to `main`.

This refresh adds [a guide to the upcoming release](upcoming.md), including Meownuscript, Boxes & Kitties, the Litterbox and where to find things in Settings. I've also updated the guides for group Roleplay, cards, helpers, images and model connections.

There are 59 pages and 31 demonstration screenshots. I've kept the reference for 201 registered macros at its October snapshot and covered the new [cast names](../macros/characters.md#cast-names) and [group turns](../workspace/roleplay.md#group-turns) separately.

### Published releases

I reviewed the changed guides for [Neconyan 1.6.2](https://github.com/platberlitz/Neconyan/releases/tag/v1.6.2) on **4 December 2026**, released at [`add3940d`](https://github.com/platberlitz/Neconyan/tree/add3940d5a050cac286642d84f200fa59e2648e8).

That edition added:

- the Agents page's [three tabs and lighter starter set](../helpers/agents.md), with a **Library** tab in place of **Browse library**
- separate [display and character names](../workspace/characters.md) on a character card
- Catelier's [reference lorebooks and web search](../helpers/catelier.md), and its recovery copy downloads
- [sound effects](../workspace/appearance.md#change-dialogue-colours) in Dialogue Colors, with the switch that turns them off
- the [data folder claim](troubleshooting.md#data-root-owned) being released when the server stops
- **Install for all users** for [extensions from a Git address](../extensions/testing.md#package-a-git-repository)
- smaller fixes for [swipes on phones](../workspace/roleplay.md), [Pawthfinder on saved connections](../helpers/tools.md#lore-and-saved-work), [chat saves in the background](../start/android.md#while-its-running) and [Scratchpad's Review](../helpers/scratchpad.md#review-a-proposed-change)

The affected guides mark what needs 1.6.2. The 1.6.1 edition covered the allowed host list, Pura's randomisers coming installed in Agents, Scratchpad's voice buttons being off until you switch them on, the cap of four for Agents running together, notices that say what went wrong and phone apps keeping replies going in the background. The 1.6.0 edition covered who heard what in group chats and Mewmory following the scene, Conversation members and lore, Scratchpad's checks, Try first, Undo and Talk mode, the docked Companions panel, Dice Roller auto rolls, character folder tabs, lorebook Health, macro warnings, Custom reasoning levels, Server Memory, What's new and Turkish. Notes for earlier versions still describe those releases.

The macro catalogue keeps its reviewed 7 October snapshot. The group scene macros new in 1.6.0, such as `{{groupPresent}}`, are described in the [Roleplay guide](../workspace/roleplay.md#who-heard-what) instead. The Scene Note starter and extension styling guide now carry the accent button guidance. The other extension examples are unchanged from their reviewed 7 October snapshots. The macro guides explain which replies are still built on the server and which macros those refuse. The newer Agent-only placeholders are documented separately and don't change the registered macro count.

The practical guides focus on common tasks and link to longer references when you need the details. Those references may change after this edition. Model features still depend on your provider and model supporting them.

## Screenshots and artwork

The two [Litterbox](litterbox.md) pictures show the 1.7.0 preview with demonstration data. I've kept the earlier screenshots below, so you'll see Story Mode and the older sidebar in those.

I retook every workspace screenshot on a computer and a phone viewport on 27 November 2026 from the 1.6.0 release branch, whose app code matched [Neconyan at 73555b9c](https://github.com/platberlitz/Neconyan/tree/73555b9c888a11d32519b179e56c860b89ec6cff) apart from a later Conversation save fix that doesn't change how these screens look. I used the default Calico Dark colours, opaque panels and demonstration chats, notes and posts with the bundled assistants. The Proofreader example runs the real edit-history workflow with a fixed sample response from a local test service, not a live model conversation.

I kept the rest for 1.6.1 and retook the Agents and Scratchpad ones the same way on 29 November 2026, from staging at [5e5b1ce4](https://github.com/platberlitz/Neconyan/tree/5e5b1ce4e8d9aafaae9c4d20c216394e830a9373), whose app code matches 1.6.1. That update showed 49 agents with a Randomisers type, and Scratchpad without Dictate or Talk mode beside Send.

For 1.6.2, I kept the workspace and Scratchpad shots and retook the Agents and Catelier ones on 4 December 2026 from staging at [29c67f19](https://github.com/platberlitz/Neconyan/tree/29c67f194018ae0ce3f5478b03c675e28439e4dc), whose app UI matches the 1.6.2 release at [`add3940d`](https://github.com/platberlitz/Neconyan/tree/add3940d5a050cac286642d84f200fa59e2648e8). Agents now shows the three-tab workspace and eight fresh-account starter helpers, and Catelier shows Mara Fenwick's dossier with its **Reference context** row.

Miso, Taro and Nori use Neconyan's existing assistant artwork, with male, female and neutral variants. Their handbook dialogue is written guidance, not a live model conversation. Gender preferences stay in the browser when storage is available.

## Credits and licences

Neconyan is maintained by [Platberlitz](https://github.com/platberlitz) and grew from SillyTavern and SillyBunny. Its original documentation and bundled original assets are distributed here under **AGPL-3.0**, with the licence included in the documentation repository.

The site uses Material for MkDocs and MkDocs under their respective licences. **Nunito** and **Fredoka One** are served locally with their SIL Open Font Licence notices. Bundled application tools keep their original authorship and licences. See [the attribution table](https://github.com/platberlitz/Neconyan/blob/staging/docs/neconyan-native-tools.md).

## Improve a guide

Report an incorrect label or workflow with the page address, your app version and what you see instead. For screenshots, use demonstration data and keep credentials out of view. Useful additions explain a task someone can actually complete, including how to recognise a successful result.

The handbook is edited as Markdown. See the documentation repository's README for local preview and publishing instructions. Search runs in the browser over the built documentation. Reading these pages doesn't need a Neconyan login or a model connection.
