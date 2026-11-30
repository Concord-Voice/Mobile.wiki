Open **Messages** and tap an existing conversation. You see the newest page, with the latest message just above the composer. You can reply with text. Older pages, edits, reactions, and file uploads have no mobile controls yet.

## Open something you received

| What arrived | What to do |
| --- | --- |
| Photo | Small photos load when they come into view. Tap a large photo to load it. If the image is too large to draw, use the file card. |
| GIF or animated attachment | If automatic GIF loading is off or reduced motion is on, tap to load or play. The app gets GIF messages through the server's GIF proxy. |
| Video | Use the inline player. Videos over 64 MiB ask before they download. Press play when ready. |
| Text or Markdown file | Eligible files up to 1 MiB show a plain-text preview. Tap **Expand** for more. Use the whole file if you need the rest. |
| Other file | On iOS, tap the card to open a supported file in Quick Look. On Android, hold the card for share or save. |

The app handles files up to 256 MiB. Some legacy formats have a lower limit. A received GIF message and an attached animated image look similar. Only the attachment has the file-sharing action.

## Share or save a copy

For touch input, press and hold the attachment. For a loaded video, hold the label above the player. With a screen reader, use the **Share or save** action.

* On iOS, choose a destination in the share sheet.
* On Android, choose **Share…** or **Save to phone…**. To save, select a destination in the system file picker.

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
