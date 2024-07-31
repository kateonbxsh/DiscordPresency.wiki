**What are callbacks?**

Callbacks are functions that you supply as an argument, that are designed to run after an asynchronous event finishes, processing the returned values or handling errors.

DiscordPresency offers the possibility to use callback functions that run after some events finish.

You can supply the extension with callbacks using the following function
```ts
discord_set_callback_function_<event_name>(callbackFunction: Function<any[], void>)
```

List of events and their respective function parameter 

| Event    | Corresponding Function | Callback function type |
| -------- | ------- | ------ |
| Presence Update  | `discord_set_callback_function_presence_update` | `function(success: boolean) => void` |