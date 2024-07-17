```ts
discord_update_presence(presence: DiscordPresence)
```
Pushes the supplied presence data to Discord. This will allow Discord to display whatever data you configured on the `presence` object.

`presence`: A `DiscordPresence` instance.

> [!NOTE]
> If you enabled the auto-update functionality, calling this function won't be necessary as it will be called automatically by the extension everytime you modify your presence.

> [!IMPORTANT]
> Make sure to call this function occasionally (only when you need to) and not on regular intervals (like putting it in a `Step` event for instance).