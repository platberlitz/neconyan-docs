---
title: Lorebook macros
guide: nori
quote: 'Ask for the entry you need. Your character probably does not need the city’s entire drainage history at breakfast.'
---

# Lorebook macros

These Macro Enhanced macros read lorebooks. You can find an entry by its title, which is stored as its memo or comment, or by its numeric identifier. Giving the book name helps when several books contain the same title.

Without a book name, the usual search order is the chat’s book, the character’s books, then global books. Books load in the background, so a first lookup can be empty while the book is still loading.

**Browser prompts only.** These macros only run in the browser. Ordinary Roleplay replies build their prompts there, so they work. Conversation replies, Deep Swipe and replies with a selected Notebook context build their prompts on the server. In 1.6.2, using one there stops the reply before the model request. In the **1.7.0 preview**, [Conversation](../workspace/conversation.md#reply-notes) sends an unsupported macro as typed. It still can't run it. Test the macros in the Macro Enhanced Playground. [Macro Enhanced in Roleplay prompts](index.md#macro-enhanced-in-roleplay-prompts) has the full list. Ordinary lorebook activation works everywhere.

## Reading lore is different from activating it

`lore` inserts entry content directly. Ordinary [lorebook activation](../workspace/lorebooks.md) selects entries using keywords, conditions and the available budget. A direct macro lookup can duplicate an entry already included elsewhere.

`loreactive` and the active counts describe the **last generation**. They don't predict what will activate on the next reply. An entry existing doesn't mean it was included.

<!-- macro-reference: lorebooks -->
