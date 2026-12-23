---
title: Model and prompt settings
guide: taro
quote: "Change one setting, send one test message, then decide. Changing nine at once is how you end up blaming the moon."
---

# Model and prompt settings

These controls change how a request is built and how the model is asked to write. You don't need any of them for a first chat. Start with the connection's defaults, change one thing at a time and judge it from a short test reply.

| What you want to change | Where it lives |
| --- | --- |
| Adding, removing or reordering Chat Completion prompts | **Presets → Prompts** |
| What loading a preset changes besides its prompts | **Presets → Parameters → Switching Presets** |
| Randomness, repetition and other sampler values | **Fine-tuning → Sampling** |
| How much the model thinks before replying | **Reasoning Effort** under **Advanced & Reasoning** (1.6.2) or **Thinking and tools** (1.7.0 preview), or the brain button beside the message box |
| How messages are merged before sending | **Connections → Prompt Post-Processing** |
| Templates, system prompts, stop strings, token counting and Structured Prefill | **Fine-tuning → Formatting** |
| Tools that extensions can let the model call | **Enable function calling** under **Advanced & Reasoning** (1.6.2) or **Thinking and tools** (1.7.0 preview) |

For Chat Completion, open **Presets → Parameters → Token Budget** (1.6.2) or **Reply length and memory** (1.7.0 preview) for **Context Size** and **Max Response Length**. For Text Completion, they're near the top of **Presets** as **Context (tokens)** and **Response (tokens)**. [Understand the limits](../start/connections.md#understand-the-limits) explains how the two relate.

## Presets and prompts {#presets-and-prompts}

### Start a preset or update your copy {#preset-updates}

**1.7.0 preview:** With Chat Completion selected, open **Fine-tuning → Presets → New**. Give it a new name and press **Create preset**. To have Miso set it up, use **Help me choose**. Three questions about purpose, length and creativity set the main prompt, reply length and temperature without calling a model. You keep your connection, model and context size. To keep edits to the preset you were on, **Save** first. To duplicate it, use **Save as**.

Look under **More** for **Import**, **Export**, **Rename** and **Delete**. New accounts start with **Pura's Director Preset 17.0**. Existing accounts keep their presets.

If there's a dot on **Presets**, select the older preset and open **Review changes**. Check **What stays yours** and **Changed by both**. **Keep mine** starts selected for conflicts. **Create updated copy** selects a fresh copy and leaves the original alone. If Neconyan can't find the original version to compare, differing text stays yours and new prompts start off. **Dismiss** hides the notice. **More → Check for updates** brings it back. This checks the presets bundled with your installation.

### Preset buttons in 1.6.2

!!! info "Changed in 1.5.5"
    I've reviewed this section against the published [Neconyan 1.5.5 release](https://github.com/platberlitz/Neconyan/releases/tag/v1.5.5) at commit **680a05f1** on 15 November 2026. In 1.5.4, the same actions sit behind unlabelled icons and prompts are added from the row under the list.

The preset buttons are labelled now: **Save**, **Save as**, **Rename**, **Import**, **Export** and **Delete**. **Save** overwrites the selected preset. **Save as** with a new name keeps the original.

### Add a prompt {#add-a-prompt}

With a Chat Completion connection, open **Presets → Prompts**.

1. Press **New prompt** above the list.
2. Give the prompt a name and text.
3. Choose where it goes under **Place after**.
4. Press **Add prompt**. It lands there switched on.

Open an existing prompt to see **Edit prompt**, or **Inspect** for one that can't be edited. It has an Edit and Preview switch and labelled **Delete**, **Reset**, **Cancel** and **Save** buttons.

Removing a prompt from the list doesn't destroy it. It moves to **Removed prompts** below the list, which only appears once something has been removed. **Add back** returns it after the selected prompt, switched on. **Delete** there removes it for good.

**Lock order** stops prompts being dragged by accident. The summary under the heading counts tokens, the units of text a model counts. It shows **Total Tokens** followed by **Chat History Tokens**, the share taken by the chat itself, so you can tell a heavy preset from a long chat.

### Switch parts of a prompt on and off {#prompt-options}

**1.7.0 preview:** In **Presets → Prompts**, open a prompt and press **Options → Add set**. Try a set called 'Pace' with a short instruction each for 'Take your time' and 'Get on with it'.

- **Only one** lets you choose either. Press the selected one again for neither.
- **Any of these** lets you combine choices, handy for genres.

Give each option a name and text, then **Save**. Tap the names under the prompt or in **Pinned prompts** beside a desktop chat. Only selected text goes at the end of the prompt. To put it elsewhere, write `{{options}}` or `{{options::Pace}}` there. Switch the whole prompt off and none of it goes out. Save the preset to keep your choices.

On a bundled row such as **Optional User Instructions** in Pura's Director Preset 17.0, **Reset** restores the whole original row, options included. Save a copy first if you've written your own.

### Parameters and Switching Presets {#switching-presets}

**1.7.0 preview:** In **Parameters**, look for **How replies are sent** for the streaming and character name settings you had under **Output** in 1.6.2. **Built-in wording** replaces **Prompt Templates**. You'll find it under **Rarely changed** along with **Switching Presets**.

**Switching Presets**, the last card, replaces the old preset linking controls. It holds **Keep API/model linked to preset**, **Keep sampling settings linked to preset** and **Remember sampling settings per model**. Check it when switching presets changes your model or sampler values and you didn't expect it to.

### Searchable lists {#searchable-lists}

Most long lists open in one searchable picker instead of a plain dropdown, on phone and desktop. Press the list, type part of a name, then press an item. The item in use carries a **Current** badge, and **No matches** means nothing fits what you typed.

Pick-one lists include the Chat Completion preset list, the Context, Instruct, System Prompt and Reasoning templates, and **Connection Profile**. Tick-many lists, such as **Active lorebooks** and the OpenRouter and NanoGPT provider lists, stay open while you choose and have a **Clear** button. Choosing from a picker does what the old dropdown did, so a preset or template still needs saving in the usual way.

## Sampling {#sampling}

**1.7.0 preview:** On NanoGPT, check the model and provider together. If the service gives an incomplete list of controls, **Temperature** and **Top P** can stay available with a warning that the provider may ignore them. On Custom connections, **Logit Bias** disappears when it wouldn't be sent.

Sampling settings decide how the model picks each next word from the options it considers likely. **Fine-tuning → Sampling** shows the controls for the active connection under **Sampling Backend**, labelled **Chat Completions** or **Text Completions**.

On Chat Completion, a control only appears when the selected provider and model accept it. If the model accepts none, the page says it uses fixed sampling and the provider chooses its own values. Text Completion offers many more controls, because local backends usually accept them.

The settings people change most:

| Setting | What it does |
| --- | --- |
| **Temperature** | Higher values make less likely words more probable, so replies vary more and can wander. Lower values make replies steadier and more repetitive. |
| **Top P** | Keeps only the most likely words whose chances add up to this share. Lower values narrow the choice. |
| **Top K** | Keeps only this many of the most likely words. 0 switches it off. |
| **Min P** | Drops words much less likely than the top choice. It trims nonsense while leaving variety. |
| **Repetition Penalty** | Makes recently used words less likely. Too high and the model avoids words it actually needs. |
| **Frequency Penalty** and **Presence Penalty** | Discourage words the reply has already used often, or at all. |
| **Seed** | The same seed with the same request can repeat a result. -1 picks a new one each time. |

**Neutralize Samplers** resets the sampler values to settings that leave the model's own choices unchanged. It's a good starting point when replies have become strange and you don't know which value did it.

Sampler values are saved with the preset. Switching presets or connection profiles can change them.

## Reasoning effort {#reasoning-effort}

**1.7.0 preview:** On a [Custom connection](../start/connections.md#custom-service), recognised models show their documented levels. **Offer every reasoning level** replaces **Hide unsupported reasoning levels**. Leave it off unless your service translates the levels itself. Gemini doesn't offer **Maximum**, or **None** on Gemini 3 and later. Settings GPT-6 refuses are left out.

If you switch models and your saved level is unavailable, chat stops before sending. Pick an available level. Agents and background requests can step down to a supported level and tell you once. Scratchpad can skip an unsupported **None** on the active connection or a profile.

Some Chat Completion models can think before writing their reply. **Reasoning Effort** asks for more or less of that thinking: **None**, **Minimum**, **Low**, **Medium**, **High**, **Extra High** or **Maximum**. More effort usually means a slower reply and more billed tokens. It doesn't guarantee a better one.

From 1.5.6, the list also starts with **Auto**, which stays selected when you reload saved settings or apply a preset. In 1.5.5 a saved Auto turned into **None**. The picker beside the message box ticks the current level, and on a phone every level fits without scrolling.

In **Presets**, open **Advanced & Reasoning** (1.6.2) or **Thinking and tools** (1.7.0 preview). You can also press the brain button beside the message box and pick a short label such as **Low** or **Med**. Both change the same setting.

Neconyan shows only the effort levels declared or documented for the selected model, in both the menu and the picker beside the message box. This applies to **NanoGPT**, **OpenRouter** and supported native connections (**OpenAI**, **Google AI Studio** on `v1beta`, **Google Vertex AI**, **DeepSeek**, **Moonshot**, **Z.AI**, **MiniMax**, **MistralAI**, **Groq**, **AIMLAPI** and **Fireworks**):

- If the current model doesn't support your saved choice, the control warns you and lists the valid choices so you can pick one before sending.
- When an OpenRouter model doesn't expose an effort setting, the **Reasoning Effort** selector is disabled. A note says your saved choice is kept for other models. The brain button beside the message box is hidden.
- When a model requires reasoning, **None** isn't offered. From 1.5.6, if your saved choice is **None** and the model is known to reject it, no effort is sent and the provider's default applies. Your saved choice stays for other models. NanoGPT thinking variants don't offer **None**.
- On native **DeepSeek**, **None** turns thinking off for **DeepSeek v4 Pro** and **DeepSeek Flash**. **DeepSeek Flash** offers only **None**, **Low**, **High** and **Maximum**. With no effort sent it still thinks, so its reply keeps reasoning room. Through a reverse proxy, **None** isn't sent and DeepSeek's default applies.
- **Claude** and **Gemini 2.5** models turn the level into a thinking budget, a share of **Max Response Length**. So a higher response limit allows a longer think. Newer Claude and Gemini 3 models receive the level name instead.
- For unlisted native models or custom proxies where supported levels aren't known, the full list stays available. **Minimum** is sent as `'minimal'` where required, and **None** is only sent where supported.

From 1.6.0, a **Custom** connection can do the same. Under **Available Models**, tick **Hide unsupported reasoning levels**. It's off to begin with and appears only when **Additional Parameters** sends the effort as an OpenAI-style string under a **Parameter Name**. With it on, **Reasoning Effort** hides the levels the model's maker doesn't list. **Auto** and **None** always stay, and a model Neconyan doesn't recognise keeps every level. The setting is saved with your settings and connection profiles.

If a reply fails after you change the level, choose one of the model's supported levels or set it back to **None** where available. Then test again.

**Request model reasoning** in the same drawer asks the provider to return the thinking so Neconyan can show it. Some providers think without returning anything you can read. **Fine-tuning → Formatting → Reasoning** controls how returned thinking is shown and whether it's added to later prompts.

## Prompt post-processing {#prompt-post-processing}

**Prompt Post-Processing** sits in the Chat Completion section of **Connections**, directly above **Connect**. Some providers reject a request unless the messages follow strict rules, such as starting with your message or never sending two messages from the same side in a row. This setting rewrites the request on the server to fit.

| Option | What it changes |
| --- | --- |
| **None** | Sends the messages as built. |
| **Merge consecutive roles** | Joins back-to-back messages from the same side, with speaker names written into the text. |
| **Semi-strict (alternating roles)** | Merges as above and turns any system message after the first into a user message. |
| **Strict (user first, alternating roles)** | Does the same and adds a short opening user message when the chat would otherwise start with the model. |
| **Single user message (no tools)** | Sends the whole request as one user message. |

Most options come in **with tools** and **no tools** versions. The **no tools** versions turn earlier tool results into plain text, and [function tools](#function-tools) stop working while one is selected.

Leave it on **None** unless the provider's error asks for alternating or user-first messages.

## Formatting {#formatting}

**Fine-tuning → Formatting** shapes the request text for Text Completion connections, where Neconyan builds one long prompt instead of a list of messages. It has five standard drawers:

- **Context & cleanup**: the context template, its story string, example separators and clean-up switches such as **Trim Incomplete Sentences**.
- **Instruct template**: the markers that tell a local model where each message starts and ends. Use the template made for the model you're running.
- **System prompt**: instructions placed before the chat, plus **Post-History Instructions** placed after it.
- **Reasoning**: how thinking blocks are recognised, shown and reused.
- **Reply controls**: reply prefixes, [stopping strings](#stopping-strings) and the [tokenizer](#tokenizer).

Below the five drawers is a separate **Structured Prefill** section, not a sixth drawer. It applies to Chat Completion, and [Structured Prefill](#structured-prefill) covers it. With a Chat Completion connection, the page hides the Text Completion-only sections and says so. Cleanup switches, **Reasoning**, **Custom Stopping Strings** and **Structured Prefill** still apply. Edit Chat Completion prompts in **Presets → Prompts** instead.

A wrong instruct template is a common cause of a local model writing your lines, repeating markers or never stopping. Check it before changing samplers.

## Stopping strings {#stopping-strings}

**Formatting → Reply controls → Custom Stopping Strings** ends a reply as soon as the model writes one of the listed strings. Enter them as a list in brackets, each in double quotes:

```json
["\n{{user}}:", "[OOC"]
```

**Replace Macro in Stop Strings**, on by default, turns [macros](../macros/index.md) such as `{{user}}` into their current values first. An entry that isn't valid in that format is ignored.

Use stopping strings when the model keeps writing past its turn, for example by starting a line as you. Keep them specific. A common word in the list will cut replies short.

## Tokenizer {#tokenizer}

A token is a piece of text, often part of a word, that models count instead of characters. **Formatting → Reply controls → Tokenizer** chooses how Neconyan counts them for Text Completion connections. The count decides how much chat history fits in the context and what token counters show. It doesn't change the model or what it receives.

**Best match (recommended)** uses the backend's own counter when it offers one, or picks a counter from the model's name. Choose a specific tokenizer only when you know the model's family and the counts are clearly wrong.

**Token Padding** adds a safety margin to each count, 64 by default, so a request estimated close to the limit still fits.

Chat Completion connections ignore this setting and count with each model's own tokenizer where Neconyan has one.

## Structured Prefill {#structured-prefill}

**1.7.0 preview:** If your connection won't take an assistant prefill, Neconyan can skip it and let the reply start normally. Check the notice before relying on a particular opening. This includes **Start Reply With**, **Assistant Prefill** and partial prefills.

Structured Prefill turns the last assistant prefill into a reply pattern. Give the model a short opening and rules for the first part of the reply, and it writes the rest. It's for Chat Completion connections, starts switched off and doesn't need an extension. Open **Fine-tuning → Formatting → Structured Prefill**, the last section on that page.

It's useful when a model keeps opening the same way, slips out of the format you asked for, or starts with a canned refusal. It won't fix a weak prompt, and it can't make a provider accept something its safety rules block.

### Try a bundled example first {#structured-prefill-example}

1. Open **Fine-tuning → Formatting → Structured Prefill**.
2. Under **Ready-to-use preset**, choose **Dialogue first** or **Action first**. The five examples fill the controls but don't save a preset or switch the feature on.
3. Review **Starter template** and the controls it filled.
4. Tick **Use Structured Prefill**, send a test reply, then read the status under the controls.

**Dialogue first** opens with a spoken line. **Action first** opens with a short action. **Choose a mood** offers three openings. **Private scene note** writes a short note, hides it and removes it from the saved reply. **Starter model** asks a separate saved connection to write the opening. That adds one model request.

The **Saved prefill preset** list is your own and starts empty. Use **Save preset** under **Prefill presets** to add the current controls under a name. **Import prefill presets** adds its names to this list. Importing or choosing a saved preset doesn't turn the feature on.

### Write a small pattern {#structured-prefill-pattern}

A short pattern is easier to debug than a long one. For example:

```text
I feel [[opt:calm|curious]]. [[keep]]
```

The model chooses 'calm' or 'curious', then continues the reply.

With **Hide the starter in chat** on, everything before `[[keep]]` is hidden. Without `[[keep]]`, the whole starter is hidden. Hiding alone keeps the text in saved history and later prompts. **Also remove the starter from saved chat** removes the generated prefix from new replies instead. Later edits aren't stripped again. Neither option rewrites older replies, and changing presets later doesn't change what an older reply hides.

The pattern starts from the last assistant prefill by default. Tick **Use a separate starter template** and write the opening in **Starter template** when you want to set it here instead.

| Slot | What it allows |
| --- | --- |
| `[[w:2-5]]` or `[[words:2-5]]` | Two to five words. |
| `[[opt:calm,curious]]` or `[[options:calm,curious]]` | One listed choice. |
| `[[re:[A-Z]+]]` or `[[regex:[A-Z]+]]` | A regular expression, a pattern that describes which text is allowed. Keep it small. |
| `[[free]]` | Free text. Follow it with a literal separator when the end is ambiguous. |
| `[[name]]` | A name from the chat, or a capitalised name when none are supplied. |
| `[[emotion]]` or `[[mood]]` | An emotion word. |
| `[[action]]` and `[[thought]]` | Short word groups. |
| `[[line]]`, `[[line:2]]` or `[[lines:2-4]]` | One line, or a number of lines. |
| `[[num]]`, `[[num:-2-10]]` or `[[number:1-5]]` | An integer or an inclusive range, up to 1,001 possible integers. |
| `[[end]]`, `[[stop]]` or `[[eos]]` | End the reply there. |
| `[[pg]]` | Text from the separate starter model. |
| `[[keep]]` | Where the hidden starter ends and the visible reply begins. |

Unknown slots and invalid ranges stop with an error. **Minimum characters after the starter** rejects very short replies. **Banned phrases (one per line)** takes one phrase per line. An entry starting with a letter or digit matches at the start of a word, so 'gaze' blocks 'gazed' but not 'stargaze'. The list uses a negative lookahead, which some providers reject. Remove the list or use **Instructions (best effort)** if your provider doesn't support that regex feature.

Leave **Newline marker** at `<NL>` unless a provider returns that text literally.

### Choose an output method {#structured-prefill-output}

**Provider schema** sends a JSON schema, a set of rules for the reply. Neconyan uses the native format for Claude, Gemini (AI Studio and Vertex AI), Cohere and OpenAI Responses, and the compatible schema where an OpenAI-compatible connection supports it. Your provider and model must accept and enforce its text pattern.

**Instructions (best effort)** asks the model to return the same format without a schema parameter. It works on all Chat Completion connections, including connections such as DeepSeek and AI21 that don't offer the required schema format. Following the pattern is up to the model.

Schema support and regex syntax vary by model. Claude rejects lookaheads, and Cohere rejects anchors and lookaheads. Use **Instructions (best effort)** for unsupported patterns. This option can't force a provider to enforce a rule it ignores.

Text Completion connections don't use Structured Prefill. Quiet helper requests, tool or web-search calls, image requests and requests with their own schema keep their usual behaviour.

### Check the result {#structured-prefill-result}

The status records the provider, model and output method. A status of **Provider accepted the request. Reply matches the full pattern.** means the provider returned text and Neconyan's complete check passed: the starter, minimum length and banned phrases. It doesn't prove that the provider enforced those rules internally.

A mismatch keeps the reply and reports that it didn't match. Rejected requests, skipped requests, incomplete replies, invalid JSON and checks too costly to finish have separate statuses. Starter-model warnings appear with the result. Saved replies keep their recorded check when you change settings or reopen the chat.

### Continue and saved presets {#structured-prefill-continue}

Neconyan decodes the JSON response as it arrives. The JSON wrapper doesn't appear in chat, and newline markers become real line breaks. A saved reply remembers its own hidden prefix, including after a browser reconnect or a server-generated reply.

**Continue overlap (characters)** repeats the last few characters of the existing reply in the requested pattern, then removes that repetition from the returned text. A mismatched overlap returns an error instead of appending unrelated text. Set it to zero to request only new text. Continue treats the existing reply literally, even when it contains text that looks like a template slot.

If a provider stops with malformed JSON, already decoded reply text is kept with an error. A token-limited response can keep its partial text without a closing JSON wrapper.

Open **Starter model** and choose a saved Chat Completion profile under **Starter connection profile** to use `[[pg]]`. Its own request runs first, with the conversation and optional **Starter instructions**. You can set **Starter token limit**, **Starter timeout (milliseconds)** and **Starter stops (one per line)**. Generated text is inserted literally, so a starter containing `[[keep]]` doesn't become a template command. If that request fails or times out, the main request continues with an empty slot and a recorded warning. **Stop** still cancels the request.

Under **Prefill presets**, use **Save preset**, **Delete preset**, **Export presets** and **Import prefill presets**. Importing adds names to the list and replaces a saved preset with the same name. It doesn't switch the feature on. Selecting a saved preset keeps your current on/off choice. The slash commands are `/sp-preset My starter` and `/sp-preset-list`. Their longer forms are `/structuredprefill-preset` and `/structuredprefill-preset-list`.

### Refusal steering {#structured-prefill-refusal}

One practical use is refusal steering. If a model keeps opening with the same canned refusal, a locked opening and restricted first choices make that opening much less likely where the provider enforces the schema. **Instructions (best effort)** is only a request. Provider safety blocks still stop the reply. A refusal that doesn't fit the pattern comes back as a mismatch and isn't rewritten. It isn't a policy bypass, and it can't guarantee a reply.

## Function tools {#function-tools}

A function tool lets the model ask Neconyan to run an action, such as a search or an image request, and read the result before finishing its reply. Extensions add these tools. In **Download Extensions & Assets**, a **Tool** tag marks an extension that adds one.

In **Presets**, open **Advanced & Reasoning** (1.6.2) or **Thinking and tools** (1.7.0 preview). Turn on **Enable function calling** to make the tools available to Chat Completion models that support them. An icon beside the switch shows whether the current provider accepts tools. **Tool Call Recurse Limit**, 5 by default, caps how many tool calls in a row one reply can make.

Each tool call is another model request and can add usage. Tools are unavailable while [Prompt Post-Processing](#prompt-post-processing) uses a **no tools** option.
