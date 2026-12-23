---
title: Dates and times
guide: miso
quote: 'For a story date, save the date you chose. The real-world clock keeps moving even when your characters take a break.'
---

# Dates and times

Core time macros read the real-world clock. Macro Enhanced adds `dateadd`, `datediff` and `dateformat` for working with a date you supply.

**Browser prompts only.** `dateadd`, `datediff` and `dateformat` only run in the browser. Ordinary Roleplay replies build their prompts there, so they work. Conversation replies, Deep Swipe and replies with a selected Notebook context build their prompts on the server. In 1.6.2, using one there stops the reply before the model request. In the **1.7.0 preview**, [Conversation](../workspace/conversation.md#reply-notes) sends an unsupported macro as typed. It still can't run it. Test the macros in the Macro Enhanced Playground. [Macro Enhanced in Roleplay prompts](index.md#macro-enhanced-in-roleplay-prompts) has the full list. The core time macros work everywhere.

Use an unambiguous date such as `2026-10-07`. Local time and language depend on where the prompt is processed. A server and a browser can have different time zones.

## Common format parts

| Part | Meaning | Example |
| --- | --- | --- |
| `YYYY` | Four-digit year | 2026 |
| `MM` | Month number | 10 |
| `MMMM` | Month name | October |
| `DD` | Day of the month | 07 |
| `dddd` | Weekday name | Wednesday |
| `HH` | Hour, 24-hour clock | 18 |
| `mm` | Minutes | 05 |
| `ss` | Seconds | 09 |
| `[at]` | Literal text | at |

Capitalisation matters: `MM` is the month, while `mm` is minutes. Names follow the active language. Date arithmetic accepts units such as days, weeks and months. The short unit `M` means months and `m` means minutes.

<!-- macro-reference: dates -->
