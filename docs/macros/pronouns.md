---
title: Pronouns
guide: miso
quote: 'Set the pronouns you want to use, then let the sentence follow them.'
---

# Pronouns

Macro Enhanced provides one set of pronouns for your **persona** and another for the **character**. Set the persona’s pronouns in Persona settings or Macro Enhanced. Both edit the same saved choice. Character pronouns belong to the card.

The default is **they/them**. A chat-specific override takes priority over the saved choice. These settings are separate from the three guide preferences on this documentation site.

**Browser prompts only.** The pronoun macros only run in the browser. Ordinary Roleplay replies build their prompts there, so they work. Conversation replies, Deep Swipe and replies with a selected Notebook context build their prompts on the server. In 1.6.2, using one there stops the reply before the model request. In the **1.7.0 preview**, [Conversation](../workspace/conversation.md#reply-notes) sends an unsupported macro as typed. It still can't run it. Test the macros in the Macro Enhanced Playground. [Macro Enhanced in Roleplay prompts](index.md#macro-enhanced-in-roleplay-prompts) has the full list. If a card also has to work in those server prompts, write the pronouns out in plain text.

## A sentence that adapts

```text
{{Sub}} {{pverb::is::are}} ready. Give {{obj}} {{poss}} bag.
```

With she/her, this becomes:

```text
She is ready. Give her her bag.
```

With they/them:

```text
They are ready. Give them their bag.
```

Capitalise the first letter of a pronoun macro to capitalise its result. The character equivalents begin with `char`, such as `Charsub` and `charpverb`.

## Forms at a glance

| Form | Example sentence | She/her | He/him | They/them |
| --- | --- | --- | --- | --- |
| Subject | ___ arrived. | she | he | they |
| Object | I saw ___. | her | him | them |
| Possessive before a noun | ___ bag | her | his | their |
| Standalone possessive | The bag is ___. | hers | his | theirs |
| Reflexive | Did it by ___. | herself | himself | themself |

You can use a preset such as `she/her`, `he/him`, `they/them` or `it/its`, or supply all five forms:

```text
{{setpronouns::xe/xem/xyr/xyrs/xemself}}
```

A custom set can end in `/plural` or `/singular` to choose whether its verbs are plural or singular. Clear a chat override with an empty argument:

```text
{{setpronouns::}}
```

In a group, the context for one specific character may be unavailable. Character pronouns then fall back to they/them unless a chat override supplies another set. Check the prepared prompt before relying on these macros for several speakers.

<!-- macro-reference: pronouns -->
