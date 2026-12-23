---
title: Litterbox
guide: taro
quote: "If you've just deleted a chat, press Undo. You can read the rest once you've got it back."
---

# Litterbox

**[1.7.0 preview](upcoming.md)**. On staging, open **Litterbox** just below **Chat Archive** in the sidebar. Find the item and press **Restore**. If you're on 1.6.2, check your [backups](backups.md) instead. Updating won't bring back something you deleted before you had a Litterbox.

=== "Computer"

    <figure class="screenshot"><a href="../../assets/images/screenshots/desktop-litterbox.webp"><img src="../../assets/images/screenshots/desktop-litterbox.webp" alt="Litterbox with seven deleted items and the timer set to 30 days" loading="lazy"></a><figcaption>Restore one item, or use Restore all on a set you deleted together.</figcaption></figure>

=== "Phone"

    <figure class="screenshot screenshot--phone"><a href="../../assets/images/screenshots/phone-litterbox.webp"><img src="../../assets/images/screenshots/phone-litterbox.webp" alt="Phone view of the Litterbox with Cosy evenings, Old maps and Harbour town" loading="lazy"></a><figcaption>Open the sidebar on your phone to get here.</figcaption></figure>

## What goes in?

Choose **Move to Litterbox** to keep a recoverable copy. You've got eight seconds to press **Undo** in the notice. Missed it? Use **Open Litterbox** or come back through the sidebar. **Keep** cancels the deletion. **Delete for good** asks again, then skips the Litterbox.

- **Characters** leave their chats where they are unless you tick **Also move its chats to the Litterbox**. The box starts unticked. With the Litterbox on, `/char-delete` also uses it.
- **Groups** go in with their chats. You keep the individual character cards. You can also delete a single chat, including a group chat.
- **Lorebooks**, **presets**, **personas** and **backgrounds** have their own filters.
- **Conversations** include whole DMs and group conversations. **Agents** and your own starter kits can come back too. Saved setups aren't starter kits.
- For an individual **note**, use **Open Notebooks** and look in **Trash**. [Deleting a whole notebook](../helpers/notebooks.md#delete-notebook) is permanent.

The Litterbox is on by default. If the server owner turns it off, you can still restore what's inside, but new deletions are permanent. If there's no room to save a copy, the move stops. I'd free some space and try again. Choosing permanent deletion at that point gives you nothing to restore.

## If Restore needs your help

For a set under **Deleted together**, **Restore all** applies to that set. Read the result afterwards. It'll tell you if a link couldn't be put back, or an extra file was damaged. Check the restored item in its usual place before clearing anything left in the Litterbox.

**Missing character or group?** Restore it first, then its chat. If it's gone for good, use **Download files** when offered to keep the chat. This can also save what's readable from a damaged copy.

**Name already taken?** Most items can come back with '(restored)' after the name. Check which lorebook your card points to if you've reused a book's name. For a character whose file is taken, rename the current one first if you want the old card back. If the old card came with chats, you can put just those under the current card. The rest stays in the Litterbox.

Newer Scratchpad sessions and memories can take precedence. If a link is still waiting for another item, restore that item and reopen the Litterbox. After restoring a persona, select it again in Conversation if needed.

### Conversations and Agents

Deleting a pal's DM moves its messages, branches, memory summary and settings. The character's schedule and your group DMs stay put. Deleting the Conversation history for a Roleplay group leaves its Roleplay chats alone.

If you've already started talking to that pal again, your newer settings stay and the old messages come back as extra branches. Automatic follow-ups count from the restore. Future reminders return, but you'll see a count of any that fell due while the DM was gone. Those are dropped.

A restored Agent only switches back on for the chat types it was on for before. If you had to restore it as a separate copy, it starts off. Make room first if your library is full. Deleting an Agent doesn't remove what it's already written.

## How long have I got?

Change **Delete for good after** here or under **Settings → Account & data → Litterbox**. It starts at **30 days**. Choose 1, 7, 30 or 90 days, **Never**, or **Custom**, enter 1 to 365 days and press **Set**.

This applies to what's already inside. If shortening the time would catch anything, you'll see how many items before you confirm. When an item's time runs out, it gets **Deleting soon** for at least another 24 hours. The server has to be running to clear it. Opening the list doesn't delete it.

!!! warning "Empty Litterbox includes items hidden by your filter"
    **Delete now** permanently removes an item. **Empty Litterbox** clears the lot. **Reset Everything** also empties it. None of these waits for the timer.

## What about Time Machine? {#time-machine}

Open **Characters & Lore → Card & Lorebook Time Machine**. If the item says **In the Litterbox**, use **Compare** to check the older version, then **Open Litterbox** to recover the item first.

- A character snapshot keeps fields. It can't rebuild the missing character file. **Restore this version** stays unavailable until you've recovered the card. Compare again before replacing its fields.
- For a missing lorebook or preset, **Restore this version** can create a new copy. I'd start with the Litterbox if you want the original links back.

After permanent deletion, Time Machine clears the versions it can remove when it's enabled and running in your browser. This can happen on opening the app or Time Machine, or when you clear items. It leaves versions alone while another copy with that name is held or the name is in use again.

## Can copies survive?

Yes. A complete [account backup](backups.md#restore-deliberately) includes the Litterbox. Restored items get their full time again. Shared Mewmory entries can survive while another chat in that story still needs them, even if that chat's in the Litterbox too.

Chat backups, settings backups, older account archives and files you've exported can all retain copies. Don't count on **Delete for good** for secure erasure.
