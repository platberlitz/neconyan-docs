---
title: Lorebooks
guide: nori
quote: "Write the bit the scene needs. The ancient kingdom's complete tax code can wait until somebody actually commits tax fraud."
---

# Lorebooks

Lorebooks hold information about your world. Neconyan can add it to a model request when it's relevant. An entry might describe a place, person, custom, object or rule of the setting.

They keep a large world usable without placing every detail in every prompt. Activated entries still use context space, the room a model has for one request. The model can also still misunderstand what it receives.

## Make your first entry

1. Open **Lorebooks** and create or select a book.
2. Add an entry for one clear subject.
3. Give it a recognisable title and write the facts the model should use.
4. Add activation keys, the words or phrases that should make the entry relevant, where the entry uses keyword activation.
5. Save it, then link or enable the book for the chat or character you want.
6. Test it with a message that should activate the entry, then inspect the resulting context.

For example, an entry about 'Glassmarket Station' might use that name and its common nickname as keys. Its content can describe the station's location, purpose and one important constraint. Unrelated history is easier to maintain in another entry.

## Attach additional books to a character

Open the character editor, then choose **Link to Lorebook** from its management menu. The additional-books picker lets you search for and select several lorebooks, including on phones and tablets. Confirm the dialog to save the selection. Reopen it to check the saved choices or clear them.

To find an entry by its title, keywords or saved text across your account, use [Search everything](index.md#search-everything). Finding an entry doesn't activate it in the current chat.

## Bring someone in before their name comes up

**1.7.0 preview:** Open **Lorebooks → Lorebook settings → Natural activation**. I'd start with a single entry per reply. A surprise visitor is fun. Six of them need a bigger table.

- **Random chance** rolls once per reply. Set **Chance per reply** and cap the result with **Entries per reply**.
- **Let AI choose** sends recent messages and short previews of up to 24 eligible entries to a model. Under **Model for choosing lore**, pick a saved profile or a **Decision preset**. An online choice can cost you an extra request. Use **API key for this preset → Save API key** for a separate provider key. OpenRouter and Nano-GPT can use the key in Connections. Local presets don't need one.
- Choose **Off** to stop both. To keep just one entry out of both, tick **Exclude from natural activation** on that entry. This goes with the book when you export it. Keywords and Pawthfinder can still bring it in.

For a duo card that already describes both people, open the saved card's **More... → Link to Lorebook → Excluded entries → Choose entries**. Check **Suggested for this card**, tick the duplicates and press **Save exclusions**. This also blocks keywords, constant entries, lore macros and Pawthfinder for that card. Other cards can still use the same book.

## Why an entry might not appear

Three things must be true:

- The book is available to the current chat.
- The entry is enabled.
- Its activation conditions are met.

Scanning settings decide which recent text is checked. Budget and ordering settings can also stop a relevant entry from fitting.

A constant or always-active entry behaves differently from a keyword-triggered one. Use it only for information that belongs in every relevant request, because it takes up space every time.

[Scratchpad](../helpers/scratchpad.md#check-a-card-preset-or-lorebook) can explain why a particular entry didn't fire. Start a message there with `/why` and the entry's name or key.

### Health and missing books {#lorebook-health}

**Health**, beside **History** in the lorebook editor, lists duplicate keys, entries that can never activate, recursion loops, invalid patterns and other problems. From 1.6.0 it also lists **Damaged entries**, records the editor can't open because their data or ID is broken. Opening Health only checks; it doesn't rewrite anything. The lorebook editor now scrolls with the whole page instead of inside its own small box.

Also from 1.6.0, when a chat links a lorebook that no longer exists, a **Missing lorebook links** notice names each one and says where the link comes from. Nothing loads from a missing book. Renaming or deleting a book in Lorebooks updates or removes every link to it, so the notice shouldn't follow your own changes. From 1.6.1, the notice waits until a character has finished loading, so it doesn't leave out the reminder to import the card's own lorebook.

## Inclusion groups {#inclusion-groups}

An inclusion group lets only one of several related entries in at a time. Use it for alternatives that would contradict each other, such as three versions of the weather or a character's moods.

Give each entry the same label in **Inclusion Group**. An entry can belong to several groups. Separate the labels with commas. When more than one entry from a group activates in the same request, Neconyan keeps one:

1. Entries still active from **Sticky** win over newly activated ones. Entries waiting out a cooldown or delay are left out.
2. With group scoring on, only the entries that matched the most keywords stay in the running. Turn it on for every book with **Use Group Scoring** in **Global Lorebook activation settings**, or per entry with **Group Scoring**, where **Use global** follows that switch.
3. If an entry from the group was already added earlier in the same request, the others are skipped.
4. An entry with **Prioritize** ticked wins. If several are, the one with the highest **Order** is chosen.
5. Otherwise Neconyan picks at random. **Group Weight**, 100 by default, sets each entry's chance: an entry with 200 is twice as likely as one with 100.

Entries without a group label aren't affected. If an entry you expected is missing, check whether another member of its group won. [World Info Lab](#inspect-activation-with-world-info-lab) shows what activated.

## Search a whole book by meaning

**Entry tools → Vectorize all** marks entries in the selected book for meaning-based retrieval. This needs the **Vectorization** tool enabled and an embeddings connection configured. Embeddings are numerical descriptions of text used to compare relevance.

1. Open the book, then **Entry tools → Vectorize all**.
2. Review the entry counts. The action covers the whole book, including entries hidden by search or on another page. Existing keywords stay intact, and disabled entries stay disabled.
3. Leave **Include constant entries** off to keep those entries always active. Turning it on makes them depend on keyword or meaning-based selection instead.
4. If offered, look at **Turn on lorebook retrieval in replies** before you confirm. It affects all active lorebooks, not only this book.
5. Confirm, then use **Index active lorebooks** or let a reply build the required index. Inspect the resulting context as you would with keyword activation.

Marking entries doesn't enable a disabled Vectorization tool. If **Search all enabled entries** is already on, it also searches enabled entries that haven't been individually marked.

## Inspect activation with World Info Lab

**1.7.0 preview:** Attach saved books directly in **Scan**. Include your active books to check how they work together, or leave them out to test one book alone. You don't have to link it to a character first.

Press **World Info Lab** in the Lorebooks library or in an open book. You can also use **Characters & Lore → World Info Lab** in the sidebar. Closing the workspace, or pressing ++escape++, returns you to the book you were in. In **Scan**, choose the current chat or pasted text, select the reply action to simulate and use **Run scan**.

**Trace** explains why entries activated, were skipped or didn't fit. This check rebuilds the context without generating a reply or editing the lorebook. It's more reliable than asking the model whether it remembers an entry by name.

## Publish from a notebook

In [Notebooks](../helpers/notebooks.md), **Use as lore** can publish a note or section to a lorebook entry. A plain link between a note and a book is only for organising. It doesn't send the note to the model.

Publishing creates or updates content, but doesn't automatically attach or enable the book for every chat. Check the book's usage after publishing. If you use automatic updates from saved note edits, remember that lore settings and the source note are still separate controls.

## Extract from existing writing

**Lorebook Distiller** can propose entries from a saved chat. Choose the source, connection and destination, then review the saved proposals. Only selected entries are written when you apply them.

Extraction uses a model and can mistake an implication or a character's belief for fact. Compare the proposal with the source before adding it to the world.

!!! taro "Taro"
    If two entries disagree, the model has received two disagreeing instructions. Increasing the context limit won't settle the argument.

For recalled events from a long Roleplay history, see [Mewmory](../helpers/mewmory.md). For private planning material, use [Notebooks](../helpers/notebooks.md).
