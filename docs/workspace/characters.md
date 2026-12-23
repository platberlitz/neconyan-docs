---
title: Characters and personas
guide: nori
quote: "A character is easier to write when they want something specific. 'Mysterious' is a mood. Hiding a stolen wedding ring is a problem."
---

# Characters and personas

A **character card** describes who the model plays. A **persona** describes who you are in the conversation. Keeping the two apart helps stop the model giving your character's traits to someone else.

## Create a useful card

[Catelier](../helpers/catelier.md) gives you a private workspace where you can draft, ask for help and review changes before saving a card. The ordinary character editor still works for quick edits.

Open **Characters**, create a character and fill in the fields you actually need. Give the character a name, a recognisable voice, a motive and a starting situation. Use the first message to show the kind of interaction you want.

A practical starting set is:

- **Identity:** who the character is and what they do.
- **Behaviour:** how they respond under pressure, affection or disagreement.
- **Relationship:** what they know about your persona at the start.
- **Situation:** where the scene begins and what is happening.
- **Voice:** a few concrete examples of how they speak.

Put each instruction where it belongs. Repeating it across fields uses up context space, the room a model has for text. It also makes it easy to change one copy later and miss another.

The editor uses **Basics**, **Definition**, **Greetings** and **Advanced** tabs. Creator's Notes are on Basics, and the favourite star sits beside the name.

From 1.6.2, **Basics** has two name fields. **Display name** is the name in Characters, Home, Chats Archive, pickers and group member lists. **Character name ({{char}})** is the name used in chats, prompts, greetings and group speakers, and by Conversation, Agents, Catelier and Mewmory. Leave it blank to use the display name. Renaming the display name leaves existing chat messages under the character name they were written with. Catelier has both fields under **Identity**, and Chub and JanitorAI imports fill them from the listing name and the card's own name. The token counts beside the fields show how much text those fields contain. They aren't the size of the complete model request.

## Play several characters on one card {#cast}

**1.7.0 preview:** Open **Basics → Cast** under **Character name** in the Classic Editor, or **Identity → Cast** in [Catelier](../helpers/catelier.md). This is for one card that plays several people. For separate cards taking turns, make a [Roleplay group](roleplay.md#group-turns).

1. Choose **Add character**. If the name already says 'Kit & Mira', try **Set up cast** to split it for you. You can have up to eight people, each with up to four comma-separated aliases.
2. Press a portrait to **Link solo card**. **Matched by name** means there's a single match in your library but no link yet. For **Solo card not found**, choose **Relink** or **Unlink**.
3. Use **Move up** or **Move down** to put them in [the order your greeting uses](../macros/characters.md#cast-names). The Classic Editor saves as you go. In Catelier, finish with **Review & save**.

Relationship Tracker uses the solo portrait for each member. In **Dialogue Colors**, use **Refresh cast colours** to copy the solo colours again if you've changed them.

## What each card field does {#card-fields}

Each field below is sent to the model in its own place in the request. In Chat Completion presets, **Presets → Prompts** shows where. The matching [macro](../macros/index.md) lets you place a field yourself.

### Description {#description}

**Definition → Description** holds who the character is: appearance, history, abilities, relationships and the way they think. It's sent with every reply, so keep it to lasting facts. Macro: `{{description}}`.

### Personality summary {#personality}

**Definition → Personality summary** is a short summary of temperament, such as 'dry, loyal, slow to trust'. Many cards leave it empty and put personality in the description instead. Use one place, not both. Macro: `{{personality}}`.

### Scenario {#scenario}

**Definition → Scenario** describes the circumstances of the conversation: where it happens, what's going on and how the character relates to you at the start. Update it, or start a new chat, when the situation changes for good. Macro: `{{scenario}}`.

### Examples of dialogue {#dialogue-examples}

**Definition → Examples of dialogue** shows the model how the character writes. Start each example on its own line with `<START>`, then write a short exchange:

```text
<START>
{{user}}: Are you coming to the market?
{{char}}: Only if you're carrying the bags. I carried them last week. And the week before.
```

Neconyan adds a missing `<START>` at the very beginning. Find **Example messages** under **Settings → Chat & Writing → Chat & messages → Prompts** in 1.6.2 or **Settings → Chat → Character prompts** in the 1.7.0 preview. It decides whether examples are sent:

- **Gradual push-out** includes them only while there's room, so they drop out as the chat grows.
- **Always include examples** keeps them in every request.
- **Never include examples** leaves them out.

A few varied examples teach voice better than many similar ones. The model also copies examples closely, so leave out facts that shouldn't be repeated.

### First message {#first-message}

**Greetings → First message** is the character's opening message in every new chat. It sets the scene, length and style the model will tend to copy, so write it the way you want replies to read.

**Alternate Greetings** offers other openings. They appear as swipes on the first message of a new chat. Group members can use them to start the conversation.

## Token counts {#token-counts}

The editor header shows the card's size as **Tokens** and **Permanent**. A token is a piece of text, often part of a word, that models count.

- **Permanent** counts the name, **Description**, **Personality summary**, **Scenario** and **Character's Note**. These are sent with every reply.
- The total also counts **Main Prompt**, **Post-History Instructions**, **Examples of dialogue** and **First message**, which may be dropped or sent only at the start.

A warning sign appears when the total is more than half the connection's context size. A large card leaves less room for chat history, so the model forgets earlier messages sooner. The counts are estimates and don't include presets, lorebooks or the chat itself.

## Keep changing facts out of the permanent description

### Switchable traits with Purrks

**Purrks** are small pieces of character instruction you can turn on separately: a mood, a trait or a scene direction. Open **Character Purrks** in the chat tools, or **Prompts** in Catelier.

Choose **Always active**, **Manual switch**, **Keyword trigger** or **Scene AI director**. Check the placement too: character description, system prompt, after chat history or a chosen depth. System and after-history placements follow the **Prefer character prompt** settings.

**Extract from card** finds supported traits without a model request and adds them switched off. **Generate Purrks with AI** asks a model, so it can cost credits. From 1.6.2, the Purrks fields in the character editor save as you type, like the rest of the editor. The import setting **Create switchable Purrks on import** also starts extracted traits off. Existing Orb fragments are converted regardless of that switch.

To remove several at once:

1. Press **Bulk Delete** in the character editor's Purrks toolbar.
2. Tick the ones to go, or use **Select all**.
3. Confirm.

The button shows how many are ticked. **Clear selection** unticks them, and **Cancel** leaves the card unchanged. This arrives with Neconyan 1.5.5. It isn't in 1.5.4 or earlier.

The Purrks travel with the card. Whether each one is switched on belongs to the chat. Keep long-term facts in the description and use Purrks for details you want to control separately.

A card works well for stable identity. Keep changing details, such as a current injury, in the chat or a suitable [writing tool](../helpers/index.md).

Use [lorebooks](lorebooks.md) for world information that should enter context selectively. Use [Notebooks](../helpers/notebooks.md) for material you want to organise before deciding whether a model should see it.

## Set up your persona

Open **Persona** to choose or edit your name, avatar and description. Write what the model needs to know about your role. Your account name alone isn't a complete character description.

From 1.5.6, each row in the bottom bar's persona picker has a pencil at its right edge, labelled **Edit** and the persona's name. It opens that persona's description in Personas and makes it the active persona, as picking it there would. Tapping the rest of the row still just switches persona. Long persona titles and Scenario Note names now wrap inside the Persona page instead of spilling out.

Check the active persona when a conversation seems wrong. Each persona has its own Conversation histories, and persona information can also affect prompts in Roleplay.

Each persona can keep its own expression set, separate from the character's set. See [Included tools](../helpers/tools.md#separate-expression-sets-for-a-shared-card) for the setup and background classification.

**1.7.0 preview:** To come back as the last persona you wrote as, go to **Persona** (**Edit** on a phone), then **More → Settings → Reopen chats with the persona from my last message**. It starts off. Leave **Auto-lock a chosen persona to the chat** off if you switch often. Chat, character and group locks still win. If you haven't sent a message or that persona's gone, you get the usual default.

### Scenario Notes

In Persona, open **Scenario Notes** to add details for one chat, such as a modern AU or route-specific facts. Several notes can be active at once, and the counter covers the base persona plus the active notes. **Preview final prompt for this chat** shows what the model will receive.

A note can also carry its own avatar. Choose **Choose avatar** in the note editor, then **Save**. **Remove avatar** returns to the normal persona picture. While the note is active, new Roleplay replies and Conversation messages use that picture, and messages already sent keep their portrait. If several active notes have avatars, the first in the list wins.

The picture is saved as an image file at its full size, so the chat shows the full picture rather than a shrunken copy. Notes created before this change keep their smaller copy until you choose the picture again. A persona card export embeds the full picture, including any Scenario Note portraits. The separate persona backup JSON keeps the saved picture path, not the image file, so the backup alone can't move those portraits to another account. Linked lorebooks still travel separately.

Scenario Notes belong to your persona, not to the character's **Scenario** field, Author's Note or Conversation's own instructions.

## Organise tags and folders {#tag-management}

Open **Manage tags** (the gear button in the tag filter bar on **Characters**) to open **Tag Management**. It uses the tags already on your cards, shows a live summary of tags, folders and notes at the top, and needs no model request.

- **Tags & Folders** works on the tags themselves:
    - Search tag names and notes. Type `c:` followed by a character or group name (such as `c:Narrator`) to find tags assigned to them. A leading `-` excludes a term, and commas mean either.
    - Filter by folder state, **Unused** or **With notes**. Sort manually by dragging the grip, or by name or usage count.
    - Create a tag with **No folder**, **Open folder** or **Closed folder**. An open folder shows its characters in the main library even when the folder isn't selected. A closed folder hides its characters from the main library until you open the folder.
    - Each tag row lets you edit its name, folder type, card visibility, colours, tag note and assigned characters or groups.
    - Under **Folder and bulk tools**, tick **Group library by folder tags** to use folders in the library. **Merge tags** folds selected tags and their notes into one tag you keep. **Delete tags** removes several at once.
- **Characters & Groups** works on the cards:
    - Search cards by name, `t:tag`, `f:folder`, `a:text`, `n:note` or `-term`. `a:text` searches the whole card: name, description, personality, scenario, first message, creator's notes, organiser note and tags. `n:note` searches the organiser note. Quotes keep a phrase together, and commas mean either.
    - Filter by type, tagged or untagged, folder state, notes or **Favourites**.
    - Each row lets you add or remove tags, write an organiser **Notes** entry, or **Open** the card.
    - To change several cards at once, use **Select shown** or tick individual rows. Then open **Bulk assign tags** to **Assign tags** or **Remove tags** across the selection.

At the top of **Tag Management**:

- **Prune** removes unused tags, plus references and organiser notes left behind by deleted characters or groups.
- **Backup** downloads a JSON file of your tags, assignments and notes.
- **Restore** imports a tag backup or notes file. When items overlap, it asks whether to **Overwrite** or **Keep Existing**.

After a delete, merge or prune, the **Undo** banner at the top of the window restores the previous state.

### Folder tabs and sorting {#folder-tabs}

From 1.6.0, the folder button in the **Characters** tool row opens **Organise folders**. Folders stay off until you turn them on, so the list keeps its space. Under **Show**:

- **Folders page** moves folders onto their own page. The folder button opens it, and **All characters** takes you back.
- **Folder tabs** adds a **Folders** row above the list, with **All characters** and one tab per folder tag. **Tabs** picks which folders appear there.

**Sort imports by site** files each new import under the site it came from, such as JanitorAI, Chub or RisuRealm. Tick **Sort imported characters by site**, then choose **Make a folder for a site the first time** or **Choose a folder for each site**.

**Sort with AI** asks your connected model to suggest folders, one request per batch. Pick a prompt under **How to sort**, from **Ready-made** or **My prompts** (**New prompt** saves your own rule), then press **Suggest folders**. Nothing moves until you press **Apply**, so read the suggestions first.

## Move and copy a card

Characters' **Import** action accepts supported card files, including PNG files with embedded card data. Use **Duplicate Character** when you want a separate version to experiment with.

For chats from another installation, see [Import as new instance](../start/imports.md#bring-chats-from-another-installation). You choose that option yourself. It creates a separate character instance with its own chat history, and doesn't attach the other installation's history to a character you already have.

**Export and Download** offers PNG or JSON. A card export carries character information. It doesn't hold a complete archive of chats, galleries, connection secrets or settings. Use [the appropriate backup](../help/backups.md) for those.

!!! taro "Taro"
    A portrait is an image. A card is data. Sometimes one PNG contains both. If an import gives you only a picture, inspect the file before accusing the character of amnesia.

## Check the result in a short chat

Ask a question that tests the character's voice, then put them in a small situation that tests their priorities. If their behaviour is wrong, revise the conflicting or vague instruction. A single good reply isn't proof that every field is working.

For help drafting the card, ask [Scratchpad](../helpers/scratchpad.md) for a proposal and review the exact change before saving it.
