Once you're ready, you will need to create the presence you want and customize it.

The way to do that is to create a struct and edit it, you can as many presences as you want!

Use: 
```js
var presence = new DiscordPresence();
``` to create a presence

Now you can use the built-in functions to edit it:

```cr
presence.setText(details: String, state: String)
``` *to set details and state of your presence*

```cr
presence.setParty(partyID: String, partySize: Integer, partyMax: Integer)
``` *to setup party details*

```cr
presence.setImageInfo(smallImageAsset: String, largeImageAsset: String, smallImageText: String, largeImageText: String)
``` *to setup image assets and their text, to disable one of the images, set the asset to ""*

```cr
presence.setTimestamp(timestampType: Const, timestampValue: Integer)
``` *to set time displayed as "Elapsed" or "Remaining", **timestampType** must be one of the constants `DISCORDTIMESTAMP.startTime` or `DISCORDTIMESTAMP.endTime`, **timestampValue** must be a UNIX timestamp, use discord_timestamp_now() for reference*

```cr
presence.setSecrets(joinSecret: String, spectateSecret: String, matchSecret: String)
``` *unique hashed strings used for "Ask to Join" and "Spectate" functionalities*

**Clearing:** 
```css
presence.clearText()
presence.clearTimestamps()
presence.clearParty();
presence.clearImages();
presence.clearSecrets();
``` *clear data from your presence*

> *Auto-Update functionality: * If you wish to push your presence to Discord every time you edit the struct, you can set the Auto-Update to `true` 
> ```cr
presence.setAutoUpdate(autoUpdate: Boolean)
```