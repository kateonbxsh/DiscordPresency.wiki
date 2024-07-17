```ts
function setAutoUpdate(enabled: boolean): void
```
Enables/disables the auto-update functionality for the presence. Enabling this on a presence will prompt the extension to push the presence automatically to Discord everytime a `.set` or `.clear` method has been called.

`enabled`: Whether or not to enable the functionality. 