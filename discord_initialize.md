```ts
function discord_initialize(ApplicationID: string): void
```
Initializes the extension and connects to Discord (if Discord is running, if it is not, it will be ready to connect as soon as a Discord instance is available).

`ApplicationID`: ID of your application found in the Developers' Portal

> [!IMPORTANT]
> This needs to be called preferably in the very beginning of your game, before anything starts, as all other functionalities won't work unless this has function has been called.