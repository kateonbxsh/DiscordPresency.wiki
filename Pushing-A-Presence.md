Once you have created and customized your presence object, and **unless you have set the auto-update to true** you need to push it to discord to update the presence, for that you need to use:

```ts
discord_update_presence(presence: DiscordPresence)
```
> *Note:* If auto-update is on, this happens automatically every time you edit your presence, so no need to use it

Note that, you can have multiple presence stored in different variables, and you can push one of them whenever you want, it's an effective way of keeping track of your presences.

Another way is to only have one presence, set auto-update to true, and edit it in each `Room Start` event, that way you know it's already updated on Discord.