After downloading the extension, you need to import it, head over to `Tools -> Import Local Package`, and import all the files from it, nothing is unnecessary.

Note that you have three resources, the extension file (obviously), a script that contains the function library and an object.
**The extension and the library are necessary** but the object can be created by yourself! (the object is still important)

For the extension to work, you need a **persistent** object to run these functions in their respective events:
```js
discord_create() //In create
discord_step() //In step
discord_async() //In Async: Social
```

In the package you will find an object called `obj_DiscordHandler` that already does that, all you need to do is place it in your game (it's persistent).

Once you have it there (or made your own object that calls those functions and that is always there), you now need to tell Discord which app you're using, so head over to your Developers Portal, grab your Application ID, and throw that into:

```ts
discord_initialize(ApplicationID: String)
```

**And you're good to go!**

> **Note:** Make sure to activate Feather on your GM IDE to help you understand the functions easily.