```ts
function discord_set_callback_function_presence_update(callback: (success: boolean) => void): void
```
Sets the callback function for presence updates. This will fire after running `discord_update_presence`

`callback`: The callback function

**Callback Function Arguments:**

`success`: Whether the presence update succeeded or not