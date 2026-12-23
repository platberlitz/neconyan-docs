---
title: Catelier
guide: nori
quote: "Start with someone interesting. We can fill in their entire childhood later, if it actually matters."
---

# Catelier

Catelier is where you build character cards. Write one yourself, ask a model to help or revise a card you already have. Your work stays in a private draft until you save it to the library.

!!! info "New in 1.6.2"
    Catelier can read lorebooks as read-only **Reference context**, search the web and **Attach existing** lorebooks from a searchable list. I've reviewed this guide against [Neconyan 1.6.2](https://github.com/platberlitz/Neconyan/releases/tag/v1.6.2) at commit **add3940d** on 4 December 2026. They won't appear in 1.6.1.

## Make your first draft

1. Open **Characters → Catelier**.
2. Choose **Create a character**, or pick an existing card to edit.
3. Start with a name and an idea in **Dossier**. Add the character's description, personality and situation in **Identity**.
4. Write an opening in **Greetings & examples**. Give the other person something to answer.
5. Choose **Review & save**, check the changes, then **Save to library**.

**Save as a new copy** keeps the existing card. Reopen unfinished work under **Your drafts**. Discarding a draft doesn't delete a published character.

**Review & save** writes a version 3 character card (CCv3). The card has complete public fields and, when there is one, its embedded portable lorebook. JSON export writes the same format. An older imported card keeps its original shape in the comparison until you save or export it.

=== "Computer"

    <figure class="screenshot" markdown>
    [![Catelier on desktop with Mara Fenwick's character dossier, reference context and conversion controls](../assets/images/screenshots/desktop-catelier.webp)](../assets/images/screenshots/desktop-catelier.webp)
    <figcaption>Keep the character's background, voice and reference context together in the dossier before generating the card.</figcaption>
    </figure>

=== "Phone"

    <figure class="screenshot screenshot--phone" markdown>
    [![Catelier on a phone showing Mara Fenwick's dossier, reference context and Convert dossier to card](../assets/images/screenshots/phone-catelier.webp)](../assets/images/screenshots/phone-catelier.webp)
    <figcaption>Pick the fields to fill, add read-only reference context if needed, then convert the dossier.</figcaption>
    </figure>

**1.7.0 preview:** For a duo, open **Identity → Cast** and [add both characters](../workspace/characters.md#cast). Try `{{char1}}` and `{{char2}}` under **Macros & pronouns → Cast macros**. The preview uses the names in your draft, so you can check the greeting before you save.

## Ask for help with the writing

Choose a connection in **Writing instructions**. Add fallback profiles if you want another connection tried when the first fails. Generated writing uses your model account. Typing your own text makes no request.

**Length, tense and style** sets the format, rough length and point of view. **Number of greetings** includes the first greeting and its alternatives. Use **What each greeting should do** to ask for different openings rather than several versions of the same scene.

Turn on **Ask questions first** to fill in missing details before a dossier or writing proposal. Answer what you want, then choose **Generate**.

From 1.6.2, the globe button beside **Reference context** switches on **Web search** for the draft. It uses the provider you set up for [Scratchpad](scratchpad.md#search-the-web), and asks for one if there is none. The reply lists its **Sources** underneath it. Only the search queries go to the search service.

**Reference context** appears on **Dossier**, **Lorebooks** and **Writing partner**. Choose **Add reference lorebooks** to pick library books the model reads as background while it writes. Tick **Include active global lorebooks** to add the ones switched on in World Info. Nothing from them is copied into the card. Very large lorebooks are checked for the entries each request needs, which shows as **Checking lorebooks** under **Live model output**.

## Settings shared by every draft {#shared-settings}

**Writing instructions** are saved to your account and used by every Catelier draft. That includes the connection, fallback order, **Maximum output tokens**, **Prefill**, **Stream live output**, **Length, tense and style**, **Number of greetings**, **Director prompt**, **Grounded prose prompt**, **Macro guidance prompt**, **NSFW instructions**, **Fields to create** and **Custom user instructions**.

**Prefill** starts the model's reply with text you set. Your provider must support assistant prefills. Kimi K3 and K3.1 Pro models also show **Partial prefill**. Those models use it instead of Prefill, and it's sent as a partial assistant prefill. Leave it blank to use Prefill. Each fallback connection uses the prefill for its own model.

**Stream live output** shows text and available thinking while the reply is written. Chat and text completion connections support it. Other connections show the finished reply.

**Custom user instructions** are directions for Catelier's writing, generation and interviews. They're shared across your drafts and aren't exported as the character's prompt.

The **Creator** field under **Details** is shared too. Changing it updates the creator name for your other Catelier drafts. It doesn't publish or rewrite their cards until you save them. From 1.6.2, a card you opened from the library keeps its own creator name unless that name is blank, so editing other fields leaves the shared name alone.

Under **Portrait**, **Image prompt guidelines (optional)** and the **Image provider supports negative prompts** switch are shared across drafts. The **Portrait prompt** and **Negative portrait prompt** stay with each draft.

## Keep only the changes you want

Read a proposal before accepting it. **Accept this field** keeps one part. **Regenerate this field** asks for another attempt. Use **Accept all fields** or **Reject proposal** for the whole result.

Accepted text still belongs to the draft. **Review & save** is the separate step that changes your library. If the library card changed while you were working, use **Compare with library** before deciding what to keep.

## Add lore and switchable traits

**Lorebooks** holds the world details that belong with the character. **Notebook sources** can supply reference material you choose to share. Review proposed lore before publishing it. From 1.6.2, **Attach existing** is a searchable list of the lorebooks in your library; tick one to attach it to the card.

Under **Prompts**, **Purrks** adds switchable traits, moods and instructions. A Purrk can stay active, use a manual switch, respond to a keyword or follow Scene AI. **Extract from card** finds existing traits and Orb fragments without a model request and starts them off. **Generate Purrks with AI** asks a model for suggestions. The **Depth prompt / Character’s Note** field on the same tab holds a short note sent near the end of the chat history. Press the expand button beside a Purrk field to write in a larger box, then **Done** to return.

In a chat, **Chat tools → Character Purrks** opens their controls. System-prompt and after-history placements follow your **Prefer character prompt** settings. Check which Purrks are active if the character's behaviour surprises you.

## Come back later

With **Where replies are written → On the server**, submitted Catelier writing can continue after you close the page. Return to the draft or **Server requests**, collect the result and review it. **Cancel** stops the work. Closing the page doesn't.

If you've edited the draft in the meantime, the saved result stays available for review rather than overwriting your newer text. If Catelier finds a local recovery copy it can't open, **Download it first** saves that copy as a file. When both copies are damaged, **Download current copy** and **Download previous copy** each save one. The server still needs to stay running. Requests written in the browser don't behave the same way when you close the page.

For a quick conversation about an idea, try [Scratchpad](scratchpad.md). For ordinary card fields and imports, see [Characters and personas](../workspace/characters.md).
