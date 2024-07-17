```ts
function setTimestamp(timestampType: DISCORDTIMESTAMP, timestampValue: number): void
```

`timestampType`: the type of the timestamp, use the `enum DISCORDTIMESTAMP`

`timestampValue`: the UNIX timestamp that represents the start/end time of the activity

Related types:

```ts
enum DISCORDTIMESTAMP {
    startTime, //displays "elapsed"
    endTime //displays "remaining"
}
```