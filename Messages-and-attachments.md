Open **Messages** and tap an existing conversation. You see the newest page, with the latest message just above the composer. You can reply with text. Older pages, edits, reactions, and file uploads have no mobile controls yet.

## Read and reply

1. In **Messages**, tap the name of a conversation. A number beside the name shows unread messages.
2. Wait while the chat says **Decrypting messages…**. The newest message appears just above the composer.
3. Tap **Message** and enter some text.
4. Tap **Send**. The button is unavailable while history loads, a send is pending, or the draft contains only spaces.
5. Tap **‹ Back** to return to the conversation list.

A chat with no messages shows **No messages yet. Say hello.** The list and an empty chat have different starting points. If the conversation itself exists, you can send the first text from that open chat. A phone showing **No conversations yet.** needs a conversation created on another client first.

The screen adjusts the composer when the keyboard appears. A failed send restores its text unless you already started a newer draft. If you lose the socket, reopen the conversation before you retry.

## Open something you received

| What arrived | What to do |
| --- | --- |
| Photo | Small photos load when they come into view. Tap a large photo to load it. If the image is too large to draw, use the file card. |
| GIF or animated attachment | If automatic GIF loading is off or reduced motion is on, tap to load or play. The app gets GIF messages through the server's GIF proxy. |
| Video | Use the inline player. Videos over 64 MiB ask before they download. Press play when ready. |
| Text or Markdown file | Eligible files up to 1 MiB show a plain-text preview. Tap **Expand** for more. Use the whole file if you need the rest. |
| Other file | On iOS, tap the card to open a supported file in Quick Look. On Android, hold the card for share or save. |

Files up to 64 MiB can load automatically when their type permits it. Larger photos or videos ask first. Above 256 MiB, the app cannot open or share the file. Some legacy formats have a lower limit. A photo above 24 million pixels appears as a file card even when its download fits. A received GIF message and an attached animated image look similar. Only the attachment has the file-sharing action.

## Read a text preview

A plain-text or Markdown attachment up to 1 MiB can show a preview under its label. The collapsed view displays up to nine lines from the first 2,048 characters. A long preview offers **Expand** and then **Collapse**. The expanded text stops at 65,536 characters. Markdown appears as source, so a heading still has its `#`.

Use the share or save action for the whole file, even if the preview shows only part. If the phone cannot read the preview, it shows the file card.

## Share or save a copy

For touch input, press and hold the attachment. For a loaded video, hold the label above the player. With a screen reader, use the **Share or save** action.

* On iOS, choose a destination in the share sheet.
* On Android, choose **Share…** or **Save to phone…**. To save, select a destination in the system file picker. Canceling the choice leaves the file unshared. If the app has not downloaded it yet, canceling the menu starts no download.

That destination gets a readable copy. Logging out of Concord clears the app's temporary files. It cannot remove a copy you already saved or shared.

## When something goes wrong

| What you see | What to try |
| --- | --- |
| No conversations yet | Start a DM from the desktop client, then reopen the Messages list on the phone. |
| Disconnected | Go back and reopen the conversation. If the server asks you to wait, give it a moment. |
| The key could not be loaded | Reopen the conversation to request its key again. The message keeps its place in the history. |
| A file download failed | Tap the retry prompt where available. A format the phone cannot play can still be eligible to share or save. |
| Sending failed | Check whether your text is back in the composer. The app preserves a newer draft if you already started one. |

See the [chat screen](https://github.com/Concord-Voice/Mobile/blob/main/src/ui/Chat.tsx) for the file limits, accessible actions, and retry behavior.
