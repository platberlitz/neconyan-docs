---
title: Find your way around
guide: miso
quote: "The chat gets the space. Everything else lives close enough to reach when you need it. Let me show you where we put the useful bits."
---

# Find your way around

Home is the starting point for your characters, recent work and connection setup. On a computer, the workspace sidebar stays beside the main area. Use **Collapse sidebar** at its top to turn it into an icon rail. The arrow expands it again. The collapsed rail keeps a clear gap between its groups and centres its icons. On a phone, open the workspace navigation when you need another page, then return to the chat.

**1.7.0 preview:** On Home, expand **Featured roleplay character** and choose **Open Mecha-Kris** if you'd like his card, the 49 entries in **Mecha-Kris’ World** and 28 expression sprites. They're only installed when you open him. Deleting him later sticks.

## Choose a mode

| Mode | What you work with | Good for |
| --- | --- | --- |
| [Roleplay](roleplay.md) | A character-chat transcript with message actions and swipes | Scenes, narration and long-form roleplay |
| [Conversation](conversation.md) | Direct messages and group conversations, with their own histories | Casual messages, ongoing friendships and a messaging-app feel |
| [Meower](meower.md) | A private character timeline with posts and reactions | Seeing your cast interact in a social feed |
| [Story Mode](story-mode.md) | A continuous manuscript view of a chat | Reading and writing without ordinary message bubbles |

Conversation keeps its own histories, so switching there opens a separate conversation. Story Mode changes how the current chat is displayed in 1.6.2.

**1.7.0 preview:** Choose [Meownuscript](meownuscript.md) in place of Story Mode to write a manuscript, even without a character. For a tabletop adventure with a Game Master, open [Boxes & Kitties](boxes-and-kitties.md). To recover a deleted chat, look for [Litterbox](../help/litterbox.md) below **Chat Archive**.

## Where things live

**Characters** holds the cast. **Characters & Lore** holds **Persona**, **Character Expressions**, **Quick Image Gen**, **BotSearcher**, **Pawthfinder**, **World Info Lab**, **Lorebook Distiller** and **Card & Lorebook Time Machine**. **Connections** selects the model service. **Lorebooks** adds relevant world information to requests.

**Notebooks** stores your own writing and files. **Scratchpad** gives you a side discussion with an assistant. **Agents** adds configured helpers around replies. **Mewmory** handles source-backed recall for saved Roleplay histories. **Gallery** shows the pictures you've made with Quick Image Gen and Scratchpad. **Chat Archive** searches and organises saved chats.

The **Fine-tuning** area contains model presets, sampling, formatting, regex scripts and prompt tools such as **Preset Tools**, **Chat Completion Tabs**, **Prompt Tags**, **Macro Enhanced**, **Prompting Lab** and **Deep Swipe**. A regex is a text-matching rule used to find or replace patterns. You can leave these controls alone while you learn the main chat.

**Appearance** holds **Background**, **Dialogue Colors**, **Termeownal UI**, **CSS Snippets** and **Regex Agent Themes**. **Troubleshooting** holds **Server**, **Console Logs**, **Debugger** and **Report an Issue**. **Settings** includes appearance, device behaviour, account controls and import tools. **Extensions → Built-in** opens each bundled tool's settings. **Extensions → Manage extensions** controls whether extensions are enabled. A switched-off sidebar tool shows **Off** and opens **Manage extensions** to turn it on.

<figure class="screenshot screenshot--phone" markdown>
[![The phone workspace menu, with three stacked cat heads next to Extensions](../assets/images/screenshots/phone-workspace-menu.webp)](../assets/images/screenshots/phone-workspace-menu.webp)
<figcaption>Open the workspace menu to find Extensions. The newer Catline icon shown here is a pile of cats.</figcaption>
</figure>

### Open Gallery {#gallery}

From 1.5.6, **Gallery** sits in the **Workspace** section just above **Chat Archive**. On a phone, open the workspace menu first. You can also find it with **Search**, or choose it under **Settings → Appearance → Quick Access Shortcuts** (1.6.2) or **Settings → Layout → Quick Access Shortcuts** (1.7.0 preview) for a top-bar button. In 1.5.5 it's only inside Quick Image Gen.

Gallery opens over the page you're on, and closing it leaves your draft and open page as they were. It lists this browser's Quick Image Gen history and the pictures saved in Scratchpad for your account, including older sessions. An empty Gallery offers **Generate image**, which opens Quick Image Gen's prompt without sending anything. **Clear local history** clears this device's Quick Image Gen history and keeps the saved Scratchpad pictures. If Quick Image Gen is switched off, the shortcut opens Extensions so you can turn it on.

From 1.5.7, press **Delete** at the top right of a picture and confirm to remove just that picture. To remove several, choose **Batch Edit**, select the pictures, then choose **Delete selected** and confirm. **Done** leaves Batch Edit. Removing a Scratchpad picture from Gallery keeps the original in its saved reply.

## Settings {#settings}

### 1.7.0 preview {#170-preview}

**Settings** remembers where you were. Try the search with an older label such as 'UI Theme' to find **Theme**, or press **Help me choose** to ask Miso. There are six tabs:

| Tab | Where to look |
| --- | --- |
| **Appearance** | Theme, Chat style, Fonts, panels and colours |
| **Layout** | Simple Mode, page tours, shortcuts, Moving UI, **On this computer** and **On this phone** |
| **Chat** | Sending messages, handling characters, **Character prompts** and auto-swipe |
| **Privacy & alerts** | **Privacy** for chat images and outside media, **Notifications** for alerts |
| **Account & data** | Account Settings, Import & Restore, [Device sync](../help/device-sync.md), [Litterbox](../help/litterbox.md), storage and memory saving |
| **Advanced** | **Reply streaming** for where replies are written, phone streaming options, autocomplete and developer settings |

The welcome screen, Miso's settings help and bundled tools such as Macro Enhanced, Prompting Lab, World Info Lab and Time Machine now have translations in all 17 languages. Names you gave things stay as you typed them.

If **Advanced** is missing, choose **Show all features** in the sidebar. Simple Mode hides it.

### 1.6.2

**Settings** sorts its drawers into five tabs. On a phone, a **Settings category** list replaces the tabs.

| Tab | What it holds |
| --- | --- |
| **Appearance** | Themes and colours, avatar and chat styles, layout, theme toggles, Custom CSS, Google Font and Moving UI |
| **Chat & Writing** | **Chat & messages**, **Characters**, **Auto-swipe & auto-continue**, **Autocomplete** and **Fine-tuning** |
| **System & Device** | **Import & Restore**, **Desktop** and **Mobile** behaviour, phone streaming options, and anything an extension adds without choosing a tab |
| **Cache & Account** | **Account Settings**, **Cache & Storage Utilities**, and **Old defaults & recovery** for untouched files left by older installs |
| **Device sync** | Moving chosen libraries between separate installations, covered in [Device sync](../help/device-sync.md) |

**Find a setting** searches every tab at once, so you don't need to know where something lives. The top of the panel holds the **Language** list, the version number and the **Account** button. From 1.5.6, a translated interface shows names you chose yourself exactly as you typed them, such as a prompt called 'Draft' or a lorebook called 'Notes'. The built-in labels around them are still translated. From 1.6.0, the **Language** list includes **Türkçe (Turkish)**, thanks to YusufErenGoc. It holds 17 languages plus **Follow browser**, the login page has the same list, and changing it reloads the page. The choice belongs to this browser, so another device keeps its own. **Admin Panel** appears there too when the server uses user accounts and you're an administrator.

## Edit and reorder the sidebar {#reorder-sidebar}

Every section heading in the workspace sidebar (**Workspace**, **Fine-tuning**, **Characters & Lore**, **Appearance**, **Troubleshooting** and **Modes**) has an **Edit sidebar** pen button on desktop and in the phone drawer, and **Settings** has the same switch. Drag a button by its grip to move it within a section or into another open section. The chat mode buttons stay in their own section.

Press **X** on a button to hide it from the sidebar. While you're editing, it stays faded in place with a **+** button to add it back, then disappears once you press **Done**. Hiding a button only takes it off the sidebar; its page and saved data stay intact. With a button focused, Alt+ArrowUp and Alt+ArrowDown move it and Delete hides or adds it back. A live message names each change.

**Restore defaults** brings back every hidden button and restores the default order for every section. **Done** leaves editing and returns focus to the pen you started from. Each change is already saved. The order and hidden buttons are saved with this account's settings on the server, not in this browser or a character card, so they follow the account across devices. The phone drawer uses the same rail, order and edit controls.

## Pin pages to Quick Actions {#quick-actions}

The **Quick Actions** group in the workspace sidebar holds shortcuts you choose yourself. To add one:

1. In 1.6.2 open **Settings → System & Device → Desktop → Desktop Quick Actions**, or use **Mobile** on a phone. In the 1.7.0 preview look under **Layout → On this computer** or **On this phone**.
2. Type at least two characters of a page, setting or tool name in the search box.
3. Choose the result to add it.

**Remove** takes a shortcut out. **Reset to defaults** brings back the starting list. Each list holds up to 12 shortcuts.

The list offers the pages that the main search finds, including Catelier, Notebooks, Scratchpad, the chat modes and the Handbook, as well as settings and bundled tools. The pen beside the **Quick Actions** heading, labelled **Edit Quick Actions**, opens the same settings.

The desktop and phone lists are separate, and they are saved in this browser rather than with your account. A shortcut only opens the page it names; it doesn't change anything on that page.

## Keep the sidebar simple

Simple Mode is opt-in. Existing accounts keep their current layout. On a new account, Nori asks **Want to keep things simple?** before the First paws tour. **Yes, keep it simple** turns on Simple Mode and shortens the tour. **No, show me everything** keeps the full sidebar. You can also use **Settings → Appearance → Simple Mode** (1.6.2) or **Settings → Layout → Simple Mode** (1.7.0 preview) later.

!!! info "Changed in 1.5.6"
    The Simple Mode sidebar, the short Connections page, **Memory**, **Updates** and the shorter tour below came in [Neconyan 1.5.6](https://github.com/platberlitz/Neconyan/releases/tag/v1.5.6). I've reviewed this section against that release at commit **d3f33f5d** on 19 November 2026. In 1.5.5, Simple Mode only hides sidebar buttons.

I'd start with Simple Mode if you're new. It keeps Home, Characters, Connections, Agents, Lorebooks, Notebooks, Scratchpad, Gallery, Presets, Persona, **Dialogue Colors**, **Find characters**, Search, Settings and the composer. **Find characters** is BotSearcher. A card you find there is added straight away and its chat opens. **Memory** opens **Story so far**, and **Updates** opens the updater without leaving Simple Mode. The tour is three steps: connect, meet a character and say hello.

Connections shows provider, key, model, **Connect** and **Test Message**, with the rest behind **More connection options**. **Memory** keeps the summary switch, **Summarise now** and the latest summary together, with a link to Mewmory when you want more control. **Updates** has **Check for updates**, which only checks. Installing still needs **Update & Restart**, or **Update APK** in the Android app.

The other **Fine-tuning**, **Characters & Lore**, **Appearance** and **Troubleshooting** pages are hidden, along with Chat Archive, Extensions, the mode switcher and the rarer chat controls. **Quick Actions** stays in the sidebar, and its pen still opens the list so you can keep it to the shortcuts you use. Nothing is deleted or turned off. Extensions you installed, active lore and running Agents stay enabled.

From 1.5.7, **Guided Swipe** and **Guided Impersonate** sit next to **Switch chat**, even with the rest of the chat bar collapsed. They show when enabled in Guided Generations. **Chat tools** opens [Author's Note](roleplay.md#authors-note) without leaving Simple Mode.

=== "Computer"

    <figure class="screenshot" markdown>
    [![Guided Swipe and Guided Impersonate beside Switch chat on desktop](../assets/images/screenshots/desktop-simple-chat.webp)](../assets/images/screenshots/desktop-simple-chat.webp)
    <figcaption>The two guided actions sit above the composer, beside <strong>Switch chat</strong>.</figcaption>
    </figure>

=== "Phone"

    <figure class="screenshot screenshot--phone" markdown>
    [![Guided Swipe and Guided Impersonate in the collapsed phone chat bar](../assets/images/screenshots/phone-simple-chat.webp)](../assets/images/screenshots/phone-simple-chat.webp)
    <figcaption>On a phone, the two guided actions stay in place when you collapse the bar.</figcaption>
    </figure>

Press **Show all features** in the workspace sidebar to restore everything. The same switch in Settings turns Simple Mode on again, and the choice is saved for your account.

=== "Computer"

    <figure class="screenshot" markdown>
    [![Simple Mode on desktop, showing the shorter Connections page](../assets/images/screenshots/desktop-simple.webp)](../assets/images/screenshots/desktop-simple.webp)
    <figcaption>Connections keeps the provider, key, model, Connect and Test Message together. <strong>More connection options</strong> opens the rest.</figcaption>
    </figure>

=== "Phone"

    <figure class="screenshot screenshot--phone" markdown>
    [![Simple Mode on a phone, showing the shorter Connections page](../assets/images/screenshots/phone-simple.webp)](../assets/images/screenshots/phone-simple.webp)
    <figcaption>The same short connection form on a phone, with OpenRouter sign-in beneath the key box.</figcaption>
    </figure>

## Search everything

Use **Search** at the bottom of the workspace sidebar, press **/** while you're not typing, or choose **Find a setting** on Home. Search finds pages, tools, modes and settings alongside saved content in your current account. Small spelling mistakes and missing accents can still match. Exact matches rank higher.

Saved results include character definitions, persona descriptions, Roleplay messages and swipes, Conversation messages, notebook notes and lorebook entries. Try a distinctive phrase from the thing you remember. Use **More saved results** to see further matches.

Selecting a result opens its page, item or chat. A chat result opens the chat. It doesn't promise to jump to the matching message. If its original character is missing, use the offered **Find in Chat Archive** action.

Search doesn't make a model request or give an assistant permission to read your notes. It searches saved content, not unsaved drafts or other accounts. Settings results depend on which controls and extensions are currently loaded. If some saved content couldn't be searched, treat that warning as an incomplete result, not proof that the item is missing.

## Tours and everyday navigation

From 1.6.0, **What's new** at the end of **Home → Home layout** shows what changed in the version you're running, read from the changelog on your own server, with every merged change listed underneath. A small dot appears when there's something you haven't read yet. A staging build says it's a preview that isn't released yet. Opening it makes no model requests.

Home offers **Replay First paws tour**. Several full-page tools also have a character-led Tour. Follow the highlighted controls yourself. The tour explains the next action while you keep control of the page.

Look beside a page's heading for **Tour**, with its expandable description below. Dismissing a tour invitation leaves the description and Tour button available. **Settings → Appearance → Page tours** (1.6.2) or **Settings → Layout → Page tours** (1.7.0 preview) lets you restore invitations or separately hide all tour buttons.

On a phone, a sheet or panel may take the full screen. Use its Back or close control to return to the chat. Opening every panel at once is rarely helpful on a small display.

!!! nori "Nori"
    Start with the scene you want to write. I'll help with the complications when you ask. I have suggestions.

Next: [Roleplay](roleplay.md), or [choose a helper](../helpers/index.md) for a specific writing task.
