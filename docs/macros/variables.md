---
title: Variables
guide: taro
quote: 'Check where a variable is saved before choosing how to read it. The name alone will not tell you.'
---

# Variables

A **variable** is a saved value with a name, such as `location` containing `Library`.

## Choose a store

| Store | Where the value belongs | Write and read |
| --- | --- | --- |
| Local | This Roleplay chat | `setvar` and `getvar` |
| Global | Your account, across chats | `setglobalvar` and `getglobalvar` |
| Macro Enhanced chat variables | A separate store in this chat | `setchatvar` and `getchatvar` |

The two chat-only stores are separate. A value written with `setchatvar` will not appear through `getvar`. If a value has to survive a Deep Swipe or a reply with a selected Notebook context, use the local store. Macro Enhanced chat variables don't work in prompts built on the server.

```text
{{setvar::location::Library}}
The scene takes place in {{getvar::location}}.
```

The setter produces no text. The second line becomes `The scene takes place in Library.`

## Writes can run more than once

A prompt may be evaluated during preview, preparation or a retry. So an increment inside it can run more than once for a single visible reply. Use an explicit action to update a story counter when exact timing matters.

## In Roleplay prompts

Ordinary Roleplay replies build their prompts in the browser, where every store works. A few kinds of reply build theirs on the server instead: Conversation replies, Deep Swipe replacements, protected Guided corrections and replies with a selected Notebook context. The rules below cover 1.6.2. In the **1.7.0 preview**, [Conversation](../workspace/conversation.md#reply-notes) can pass unsupported macros on as typed. Seeing the text in a reply doesn't mean a variable was saved.

On the server, local variable writes made while preparing the prompt are saved together with the accepted reply. A failed request doesn't save them, and recovering a reply that already finished doesn't repeat them.

- Local variables can be read and written.
- Global variables can be read. Writing one stops the reply, because it can't be saved together with a chat reply. Use a local variable instead.
- Lorebook scanning can read variables but not write them. Put the write in a preset prompt or a message, not in a lorebook entry or its keys.
- The Macro Enhanced chat-variable macros, such as `setchatvar` and `getchatvar`, are browser-only and stop a server-built reply. See [Macro Enhanced in Roleplay prompts](index.md#macro-enhanced-in-roleplay-prompts).

## Short spelling for ordinary variables

With newer macro support enabled, a dot reads a local variable and a dollar sign reads a global variable:

```text
{{.location}}
{{$preferred_style}}
```

Use these prefixes for the operations below. Replace `score` with your variable name.

| Example | Meaning | Output |
| --- | --- | --- |
| `{{.score = 3}}` | Save 3 | Nothing |
| `{{.score += 2}}` | Add 2, or append text for text values | Nothing |
| `{{.score -= 1}}` | Subtract a number | Nothing |
| `{{.score++}}` | Add 1 | New value |
| `{{.score--}}` | Subtract 1 | New value |
| `{{.score ?? 5}}` | Use 5 only if the variable is missing | Existing value or 5 |
| `{{.score ??= 5}}` | Save 5 only if missing | Existing value or 5 |
| `{{.score == 3}}` | Compare as text | true or false |
| `{{.score != 3}}` | Check different text | true or false |
| `{{.score > 3}}` | Compare numbers | true or false |
| `{{.score >= 3}}` | At least 3 | true or false |
| `{{.score < 3}}` | Below 3 | true or false |
| `{{.score <= 3}}` | At most 3 | true or false |

The fallback operators below also replace values that count as false, including 0. Their double pipes are valid *within variable shorthand*:

```text
{{.score || 5}}
{{.score ||= 5}}
```

The first reads a fallback without saving it. The second saves the fallback when needed. Use `??` or `??=` when a saved zero must be kept.

## Named macros

The ordinary local and global macros are core features. The six names containing `chatvar` or `ChatVar` belong to Macro Enhanced. In slash-command scripts, use Macro Enhanced’s `/me-chatvar` commands to work with its separate store. Built-in slash commands with similar names can use the ordinary store.

<!-- macro-reference: variables -->
