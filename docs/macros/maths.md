---
title: Maths
guide: taro
quote: 'Use a calculation for arithmetic. Let the model spend its attention on the story.'
---

# Maths

These Macro Enhanced macros calculate numbers before the prompt reaches the model. Write each number with a decimal point and without thousands separators.

**Browser prompts only.** These macros only run in the browser. Ordinary Roleplay replies build their prompts there, so they work. Conversation replies, Deep Swipe and replies with a selected Notebook context build their prompts on the server. In 1.6.2, using one there stops the reply before the model request. In the **1.7.0 preview**, [Conversation](../workspace/conversation.md#reply-notes) sends an unsupported macro as typed. It still can't run it. Test the macros in the Macro Enhanced Playground. [Macro Enhanced in Roleplay prompts](index.md#macro-enhanced-in-roleplay-prompts) has the full list.

`calc` works out an expression. The smaller helpers suit a single operation, such as keeping a value between 0 and 100. List helpers accept comma-separated values by default.

<!-- macro-reference: maths -->
