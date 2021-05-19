# Slash Commands

In discord-rose there's native support for the new slash commands / interactions present in Discord.

These are built ontop of the existing command handler in order to allow for easy access to add slash commands without having to change how your commands already work, to get started, all you have to do is add the `interaction` property to CommandOptions, like so:

```js
worker.commands
  // ...
  .add({
    command: 'hello',
    interaction: { // raw interaction object from discord https://discord.com/developers/docs/interactions/slash-commands#applicationcommand
      name: 'hello',
      description: 'Hi!'
    },
    exec: (ctx) => {
      ctx.reply('World!') // we tried our best to keep all of our methods the same
    }
  })
```

As you can see we tried to keep all of the methods the complete same, but obviously, some are going to be missing when enabling an interaction. Here are a few properties/methods that will error out:

### On Slash Commands
- react()
- delete()
- message

### On Message Commands
- interaction *the interaction object*

Since these will error if attempted to access, you can properly discern between a slash command and a message command via the `isInteraction` property, or via `if (ctx.prefix === '/')` which is false on CommandContext and true on SlashCommandContext.

For the most part though, you should be fine to do normal things with your slash commands as you would with your message commands, unless you're interacting with those methods.

Other changes to existing methods that won't error but will act different

- .send() will return null
- .reply() will return null
- .reply(data, mention) will not take a mention property because it can't mention
- .sendFile() will return null
- .embed().send() will return null
- .args() can be strings/numbers/booleans/IDs rather than just strings
- .prefix will always be '/' on slash commands

## Custom SlashCommandContext

At the moment even though SlashCommandContext is purely functional, it still has to be replaced via the same method outlined in [how to customize CommandContext](./Command-Handler#custom-commandcontext) except replace `commands.CommandContext` with `commands.SlashCommandContext`, due to a technical limitation we can't combine commands.CommandContext with SlashCommandContext without some really janky code, so instead you can likely just copy and paste but extend by `SlashCommandContext`.

## Caveats

Some caveats with slash commands being integrated directly into the current CommandContext system is it makes it a little weird to work with along side with normal message commands, things like your `interaction` object being a bit less advanced since it's in the end built down into your `args` rather than that values object. More advanced commands will likely require a bit of strange code to work with raw interactions and might make it worth it just to do your own custom implementation of slash commands.

## Express server routing

Coming soon we'll have the ability to use HTTP requests rather than purely websocket based interactions.