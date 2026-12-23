---
title: Names and character cards
guide: miso
quote: 'Write the greeting once and let the names follow whoever you choose.'
---

# Names and character cards

These core macros read the active persona, character card or group. Empty card fields usually produce empty text. They read what is saved. They don't invent missing character details.

In a solo chat, the character and persona are straightforward. In a group, the current speaker and group settings affect the result. Check the actual prompt if a group member’s name looks wrong.

## Cast names {#cast-names}

**1.7.0 preview:** With Kit first and Mira second in [Cast](../workspace/characters.md#cast), `{{char2}} took the last biscuit. {{char1}} noticed.` gives you 'Mira took the last biscuit. Kit noticed.' Swap them on the card and Kit's the thief.

`{{char1}}` through `{{char8}}` follow the order on the card. `{{cast}}` lists the names and `{{castCount}}` gives you `2` here. With no cast, `{{char1}}` and `{{cast}}` give you `{{char}}`, the count is `0` and the other slots are empty.

## Core reference

<!-- macro-reference: characters -->
