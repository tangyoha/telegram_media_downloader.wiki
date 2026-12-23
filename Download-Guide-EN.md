# Download a message, filter a channel or forward posts

[Wiki home](https://github.com/tangyoha/telegram_media_downloader/wiki/Home) · [中文](https://github.com/tangyoha/telegram_media_downloader/wiki/Download-Guide)

Once you sign in to Telegram, you can use the web console without a bot. New here? Start with [Your first download](https://github.com/tangyoha/telegram_media_downloader/wiki/First-Download-EN). To send commands from your phone, see the [Bot guide](https://github.com/tangyoha/telegram_media_downloader/wiki/Bot-Guide-EN).

| Goal | Choose in the web console | When it runs |
| --- | --- | --- |
| Save an attachment from a message | New task → Download | Joins the queue when submitted |
| Filter a range of channel history | Settings → Channel tasks | Next time the downloader starts |
| Send existing messages to another chat | New task → Forward | After confirmation |
| Keep forwarding new messages | New task → Watch and forward | Checks for new posts after registration |

## Start with one message

1. In Telegram, pick a small attachment you have permission to save and copy the message link. In `https://t.me/minios_news/354`, the channel is `minios_news` and the message ID is `354`. This example may contain a large file.
2. Go to **New task → Download**, paste the full link and select **Create task**. You can also enter the channel username and message ID separately. Leave `chat: []` in place for on-demand downloads.
3. Open the task to see progress. When it finishes, look on **the device running the downloader**. By default files go under `downloads/` in the working directory, grouped by chat title and year and month. For Docker, check the host directory or volume mounted at `/app/downloads`.

Keep the `/c/` in private channel links. Forum links can use `https://t.me/username/topicID/messageID`. Each link selects one message ID. Other attachments in the same album may have their own IDs. This field does not accept invitations, channel home pages or comment links containing `?comment=`. For a comment attachment, copy the message link from the discussion group itself.

## Read a range of channel history

Suppose you want to check messages 350 through 354 in `minios_news` and save only documents up to 20 MB. Choose one of the following methods.

**In the web console**

1. Open **Settings → Channel tasks → Add channel**. Enter `minios_news`, first ID `350` and last ID `354`. If the channel is already listed, edit that rule.
2. Enter `media_type == 'document' and file_size <= 20MB` in **Filter rule**. For local files only, leave **Upload destination** blank and make sure cloud uploads are off.
3. Select **Add** or **Apply**, then **Save changes**. Restart the downloader and check the task list. Refreshing your browser does not start a scan.

**In YAML**

Stop the downloader and back up `config.yaml` and `data.yaml`. Replace the empty `chat: []` with the block below. If you already have other channels, add just the new list item and keep the existing settings and progress. Save and start the downloader.

```yaml
chat:
  - chat_id: minios_news
    last_read_message_id: 350
    end_message_id: 354
    download_filter: "media_type == 'document' and file_size <= 20MB"
```

- **Both ends are included.** Enter `354` for both IDs to check just one message. Leave the last ID blank or set it to `0` in YAML to read up to the latest message in this scan. The scan ends there.
- **The limit counts messages.** With `limit: 5`, the scan reads up to five messages. Text posts, gaps from deleted IDs and unmatched attachments can leave you with fewer files than expected.
- **Progress is saved.** The downloader updates the starting point for the next scan and records retry IDs in `data.yaml`. Filtered messages also advance the starting point. After broadening a rule, submit a missed message by link or back up your progress and explicitly set a range to rescan.
- **A channel identifier** can be a public username, a signed numeric chat ID or `me` for Saved Messages. The number after `/c/` in a private link is only part of the chat ID. If you already use a bot, try `/get_info` to find the full ID.

## Write a filter

Only messages that match the condition pass. Test a small range first. **Settings → Downloads & filters** also limits which media types and formats can be saved. For example, an MP4 sent as a file may be classified as a `document`.

| Goal | Enter in the web console’s **Filter rule** field |
| --- | --- |
| Photos or videos only | `media_type == 'photo' or media_type == 'video'` |
| Videos or documents up to 20 MB | `(media_type == 'video' or media_type == 'document') and file_size <= 20MB` |
| Caption includes #release, even across multiple lines | `caption == r'(?s).*#release.*'` |
| Original file name ends in .pdf, ignoring case | `file_name == r'(?i).*\.pdf'` |
| Messages sent in January 2025 | `message_date >= 2025-01-01 and message_date < 2025-02-01` |
| Messages in forum topic 41 | `topic_id == 41` |

Use straight single quotes around text. Leave numbers and dates unquoted. Write sizes as integers followed immediately by `B`, `KB`, `MB`, `GB` or `TB`. Each unit is 1024 times the previous one. Dates use the downloader process’s time zone, which may differ inside a container. Regular expressions match the entire field. Put `.*` on both sides to find text anywhere in it. In YAML, use `download_filter: >-` and indent the expression two more spaces on the next line to preserve backslashes.

You can also compare `id`, `media_width`, `media_height`, `media_duration`, `sender_id` and `reply_to_message_id`. Some messages lack these values. With a bot enabled, use `/get_info` to inspect a message and `/add_filter` to check the syntax.

## Send messages to another chat

> **These actions send real messages from your signed-in Telegram account.** Make sure you have permission to share the content and post in the destination. Try one message in a chat you control first. Protected content cannot be forwarded.

- **Forward history.** Choose **New task → Forward** and enter different usernames or chat IDs for the source and destination. Enter a first ID you have checked and leave the last ID blank for one message. For a range, enter a positive last ID at least as large as the first. Both ends are included. Choose **Copy messages** to hide the forwarding attribution or **Forward as is** to keep it. Select **Review forwarding → Confirm forwarding**.
- **Watch new messages.** Choose **New task → Watch and forward**, enter the source, destination and method, review and select **Start listening**. A new rule starts after the current latest message. It resumes from its saved position after a restart. Pause it in task details or use **Stop listening** to remove the web rule. Sent messages stay in the destination.
- **Download and re-upload.** Enter an **Upload destination** in a channel task or set `upload_telegram_chat_id` on that entry. The downloader re-uploads matching content to Telegram on the next startup. Local copies are kept by default. Use one of the first two options for a direct copy or forward.

The web forwarding and listener forms have no filter field. A channel’s `download_filter` applies only to that channel rule. For filtered direct forwarding, use [Bot commands](https://github.com/tangyoha/telegram_media_downloader/wiki/Bot-Guide-EN). Avoid duplicate listeners or loops such as A → B → A.

## Find a missing file

Check that the signed-in account can open the original message, then check the ID, filter, media types and save folder. Ready tasks take turns one file at a time, so a queued task may be waiting for the current file. If a send has an uncertain outcome or duplicate protection appears, check the destination and keep the original records before considering another attempt.

[Folders, naming and formats](https://github.com/tangyoha/telegram_media_downloader/wiki/Configuration-EN) · [Restarts and recovery](https://github.com/tangyoha/telegram_media_downloader/wiki/Recovery-EN)
