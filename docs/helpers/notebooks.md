---
title: Notebooks
guide: nori
quote: "Keep the good idea somewhere you'll find it again. Naming six notes 'new idea final' is a bold interpretation of that advice."
---

# Notebooks

Notebooks is a place to write and keep reference material inside Neconyan. Use it for outlines, character research, drafts, files and linked notes. You don't need an open chat or a model connection to write.

=== "Computer"

    <figure class="screenshot" markdown>
    [![Notebooks on desktop, with the notebook list, a note in Read view and its properties](../assets/images/screenshots/desktop-notes.webp)](../assets/images/screenshots/desktop-notes.webp)
    <figcaption>A staged notebook. Desktop layouts can sit beside the chat or use the full width.</figcaption>
    </figure>

=== "Phone"

    <figure class="screenshot screenshot--phone" markdown>
    [![Notebooks on a phone, with a note open in Write view and Note tools closed](../assets/images/screenshots/phone-notes.webp)](../assets/images/screenshots/phone-notes.webp)
    <figcaption>Phone tabs separate the notebook list, current note and details. Note tools stays folded until you need it.</figcaption>
    </figure>

## Create and save a note

1. Open **Notebooks** in the workspace.
2. Choose **New notebook** for a collection, or start in **Inbox**.
3. Use **New note**, a template or **Quick note** to begin writing.

From 1.5.6, the first open after an install or update no longer sits on a blank page for several seconds. The server now prepares the note editor while it starts.

**Write** edits Markdown, which is plain text with simple formatting marks. **Read** shows the formatted result. **Outline** helps you move between headings. On a phone, use the Notebooks, Note and Details tabs. **Back to chat** returns to the conversation.

A property block at the start of a note opens with `---` and closes with `---` or `...`. Without the closing line, Neconyan treats it as ordinary text. Lists still continue when you press Enter. Details shows a warning and leaves your text untouched so you can fix it in Write view.

Watch the save status:

| Status | What it means |
| --- | --- |
| **Saved on server** | The server has accepted the saved version |
| **Saving** | The save hasn't finished |
| **Saved on this device only** | A local copy exists, but server saving hasn't been confirmed |
| **Conflict** | Another saved version needs your attention |
| **Could not save** | Read the error and keep a copy of important text |

You can use ++ctrl+s++ or ++cmd+s++ to save. A recovery copy kept in your browser is useful, but it isn't an independent backup.

### On a phone {#phone-layout}

From 1.5.6, the note gets more room on a phone. The desktop layout is unchanged. In 1.5.5 these controls are all shown at once.

- Search and **New note** stay above the note list. **Notebook options** holds the notebook picker, folders, favourites, recent notes and notebook tools such as Graph and Export.
- In **Note**, **Write**, **Read** and **Outline** stay visible. **Note tools** holds formatting, folding, discussion, full screen and Trash.
- **Exit full screen** stays visible even when **Note tools** is closed.
- **Help** in the header shows Miso's tour invitation.

These panels start closed each time you open Notebooks. Switching panes keeps your draft.

## Resolve a conflict

If another device or action changed the note, use **Compare**. Then choose **Use server version**, **Save mine as a copy** or **Keep mine**, depending on which text you want. Don't replace a newer version until you've compared it.

History and Trash help recover earlier work. Export important notebooks separately as part of your backup routine.

## Delete a whole notebook {#delete-notebook}

**1.7.0 preview:** Export the notebook first if you want a copy. Choose **Delete notebook** beside **Rename notebook**. On a phone open **Notebook options** first. Check the name and note count. **Keep notebook** cancels.

Confirming permanently deletes every note in that notebook, including its Trash. It doesn't go to the [Litterbox](../help/litterbox.md). Obsidian sync stops for that notebook. Lore you've already published stays in its lorebooks. If it was your only notebook, you'll get a new empty one.

To remove just one note, use **Delete** above the note. That one goes to Trash.

## Organise and link

Properties hold tags, aliases, a note type and custom fields. Use folders and clear titles to keep related work findable. Links such as these connect notes within a notebook:

```markdown
[[Glassmarket Station]]
[[Places/Glassmarket Station|the station]]
![[Scene outline]]
```

The graph shows saved note links. The property table filters and sorts fields such as tags or note type. JSON Canvas files let you arrange notes and connections visually. Use **Save canvas** to save those edits.

Markdown and supported canvas content can move between Neconyan and compatible tools such as Obsidian. Neconyan doesn't run Obsidian plugins.

## Decide what an assistant can read

Notebook AI permissions begin at **Nothing**. Other choices are **Read** and **Read and suggest edits**, with notebook, note and temporary sharing controls.

**Talk about this note** copies the current note into a chosen Roleplay or Conversation draft. It doesn't send it. Review the composer before sending.

**Ask Scratchpad** opens a note-specific side discussion with temporary access to the shared note or selection. Preview the exact text first. Linked notes, the open story, the character and your persona aren't automatically added to that note-only discussion.

!!! taro "Taro"
    A link makes a note easier to find. It doesn't grant permission to read it. This is one of the rare occasions where the boring distinction is the important one.

## Review suggested edits

An assistant proposal appears as **Not saved yet**. Review the current and proposed text, then choose **Save change**, **Not now** or **Decline** where offered.

The setting **Allow assistants to save changes I request** can permit direct saves for eligible notebook actions during a limited period. Scratchpad proposals still need review, and lore publication still needs its own approval. Don't assume one permission changes every writing tool.

## Notes as reference or lore

Reference use is separate from assistant editing permissions. **Not used** is the default. **Available as reference** allows relevant sections, and **Pinned** includes the whole note when it fits. Use **Preview for this chat** to check what would be included.

**Use as lore** publishes a note or section into a lorebook entry. Associating a notebook with a book doesn't publish its contents by itself. Afterwards, check that the book is attached and enabled for the intended chat. Sections already published as lore are left out of note reference selection to avoid duplication.

## Import and export

Export a notebook, folder or selected notes as Markdown in a ZIP. The export doesn't include revision history, AI permissions or lore bindings. Importing supported Markdown or ZIP content creates a separate notebook with private defaults. It doesn't silently grant its notes to assistants.

For files, advanced properties, canvas details and optional Obsidian Headless support, read the [full notebook reference](https://github.com/platberlitz/Neconyan/blob/staging/docs/notebooks.md).
