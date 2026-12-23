# Control the downloader in a private Telegram chat

[Wiki home](https://github.com/tangyoha/telegram_media_downloader/wiki/Home) · [中文](https://github.com/tangyoha/telegram_media_downloader/wiki/Bot-Guide)

To paste a link in a browser, go straight to the [Download guide](https://github.com/tangyoha/telegram_media_downloader/wiki/Download-Guide-EN). A bot lets you send commands from your phone while the downloader is running. Files stay on the device running the downloader.

## Connect your own bot

1. Use your own API ID and API Hash to [sign in to Telegram in the downloader](https://github.com/tangyoha/telegram_media_downloader/wiki/First-Download-EN). This user account reads linked messages, downloads channel history and sends forwarded messages. The bot handles commands and attachments sent directly to it.
2. Open [@BotFather](https://t.me/BotFather) in Telegram, send `/newbot`, choose a display name and username, and store the token privately. **Enter the token only in your own downloader.** Keep tokens, API hashes, login codes and session files out of bot messages, group chats and public issue reports.
3. In **Settings → Bot & forwarding**, turn on **Enable bot** and enter the token. Leave **Allowed user IDs** blank for your first test. Select **Save changes** and restart the downloader. If you only create tasks on demand through the web or bot, the channel task list can stay empty.
4. From **the account signed in to the downloader**, open a private chat with the bot you created and send `/start` or `/help`. A list of commands confirms the connection. Send all further commands to your own bot. BotFather manages bots. Commands in group chats are ignored.

Without the web console, stop the downloader and edit `config.yaml`. Keep your existing `api_id`, `api_hash`, sign-in settings and tasks. Set the following two top-level keys, replacing the placeholder with your own token. Edit existing keys in place. Save and start the downloader.

```yaml
bot_token: "REPLACE_WITH_YOUR_OWN_BOT_TOKEN"
allowed_user_ids: []
```

## Inspect a message and download it

Send one command per message. These examples use a public channel to illustrate the format. The sample attachment may be large, so start with a small file you have permission to save.

| Send to your bot | What happens |
| --- | --- |
| `/get_info https://t.me/minios_news/354` | Inspect the chat ID, message ID, media type, size and other fields |
| `https://t.me/minios_news/354` | Download this message’s attachment. Send the link by itself |
| Send or forward a media attachment to the bot | Save the attachment the bot receives. Only share files you want the bot to receive |
| `/download https://t.me/minios_news 354 354` | Check just one message by using the same first and last ID |
| `/set_language en` | Change downloader and bot messages to `en`, `zh`, `ru` or `ua`. The web interface has its own language setting |

Check the bot’s progress reply. When the download finishes, look in the downloader’s save folder, by default `downloads/` in its working directory. If the web console is enabled, you can also see progress in its task list.

## Batch downloads and filters

Send the first line to check the syntax. Review the source and range, then send the second line separately to start a download.

```text
/add_filter media_type == 'document' and file_size <= 20MB
/download https://t.me/minios_news 350 354 media_type == 'document' and file_size <= 20MB
```

- **Include the filter each time.** `/add_filter` only checks the expression. It saves nothing and starts no download. Append the condition to the actual command without outer quotes or brackets. See the [Download guide](https://github.com/tangyoha/telegram_media_downloader/wiki/Download-Guide-EN) for more examples.
- **Both IDs are included.** `350 354` checks that range. `350 0` reads through the latest message in this scan. Avoid `1 0` for your first test as it can read the entire channel.
- **Private channels** can be selected with a copied message link from the channel. Keep the `/c/` and full path. The two IDs after the link still determine the range. The account signed in to the downloader needs access to that channel.
- **In a forum**, a root link covers all topics. Using a message link from a topic as the source for `/download` or `/forward` restricts the range to that topic. Sending the same link alone downloads just that message. Batch commands reject links containing `?comment=`.

## Forward history, watch new posts or send comments

> **These commands send real messages from your signed-in user account without a second confirmation in the web console.** Check that you may share the source content and post in the destination. Try one message in a chat you control before increasing the range. Protected content cannot be forwarded, and bots cannot be destinations.

These are templates. Replace `<source>` and `<destination>` with full links to two different channels or groups. Replace `<post>` with a link to a channel post that has comments enabled. Remove the angle brackets. Replace both occurrences of `42` with your source message ID. Pick only the line you need.

```text
/forward <source> <destination> 42 42
/listen_forward <source> <destination> media_type == 'photo'
/forward_to_comments <source> <post> 42 42
```

- `/forward` sends existing messages. You can append a filter after the two IDs. The account owner can use `me` as the destination to test with Saved Messages. The default `copy` hides forwarding attribution. Use `forward` to keep it. Set the default in **Bot & forwarding** or with `telegram_forward_mode`.
- `/listen_forward` takes no first or last ID. A new rule starts after the current latest message. This example forwards only new photos. Listening resumes from a saved position after a restart. A single forum topic link cannot be the source of a listener. A whole-forum listener may pause after a restart. Check its scope, then repeat the same command to retain the saved position. Avoid duplicate web rules and forwarding loops.
- `/forward_to_comments` sends the selected source messages to the discussion linked to the target post. Use the post’s own link, such as `https://t.me/username/postID`. You need permission to post in the discussion group. You can append a filter after the two source IDs.

## Stop a task

Send `/stop` in the private chat. Pick downloads, forwarding or listeners, then choose a task number. **All** stops every task shown in that category on this menu. If the buttons have expired, send `/stop` again. **Stopping a listener removes its rule.** Messages already sent stay in place. To change a listener’s filter or method, stop the old rule first. A new rule starts at registration, so use an explicit range to cover any gap. Stop listeners created in the web console from their web task details.

## Who can use the bot

Only the signed-in account can use it by default. To share access, enter verified **numeric Telegram user IDs** in **Allowed user IDs**, separated by commas. Save and restart. Do not enter a group ID, phone number or bot token.

- Other authorized users can use your signed-in account to act on groups and channels it can access, including requesting forwards. The list does not restrict them to one channel. Only grant access to people you trust.
- Only the owner can use these commands for private conversations with users and their own Saved Messages. The Telegram login notification account `777000` is excluded. Additional users can stop only their own bot tasks. The owner can stop everyone’s bot tasks.
- To revoke access, remove the user from the list and restart. Their saved listeners remain inactive. Review existing rules before restoring access. To retire a rule permanently, use `/stop` while it is still visible.

## No reply or uncertain delivery

Check that the downloader is running, the Telegram user is signed in, and the private chat and sending account are correct. If switching bots produces `bot_identity_mismatch`, check that the token and saved bot session belong to the same bot. If delivery is uncertain, inspect the destination and keep the delivery records to avoid sending duplicates.

[Configuration](https://github.com/tangyoha/telegram_media_downloader/wiki/Configuration-EN) · [Restarts and recovery](https://github.com/tangyoha/telegram_media_downloader/wiki/Recovery-EN)
