Once you're ready, you will need to create the presence you want and customize it.

The way to do that is to create a struct and edit it, you can as many presences as you want!

Use: 
```ts
var presence = new DiscordPresence();
```
to create a presence

Now you can use the built-in functions to edit it:

```ts
presence.setText(details: string, state: string)
```
to set details and state of your presence

```ts
presence.setParty(partyID: string, partySize: number, partyMax: number)
``` 
to setup party details

```ts
presence.setImageInfo(smallImageAsset: string, largeImageAsset: string, smallImageText: string, largeImageText: string)
``` 
to setup image assets and their text, to disable one of the images, set the asset to ""

```ts
presence.setTimestamp(timestampType: DISCORDTIMESTAMP, timestampValue: number)
``` 
to set time displayed as "Elapsed" or "Remaining" 
- `timestampType` must be one of the enum `DISCORDTIMESTAMP.startTime` or `DISCORDTIMESTAMP.endTime`
- `timestampValue` must be a UNIX timestamp, use `discord_timestamp_now()` for reference

```ts
presence.setSecrets(joinSecret: String, spectateSecret: String, matchSecret: String)
``` 
unique hashed strings used for "Ask to Join" and "Spectate" functionalities

*Clearing data:* 
```ts
presence.clearText()
presence.clearTimestamps()
presence.clearParty();
presence.clearImages();
presence.clearSecrets();
```

> *Auto-Update functionality: * If you wish to push your presence to Discord every time you edit the struct, you can set the Auto-Update to `true` 
```ts
presence.setAutoUpdate(autoUpdate: Boolean)
```