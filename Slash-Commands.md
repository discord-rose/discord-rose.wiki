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

## Options

As you likely know, you pass options to the slash command interaction object, this doesn't really fit well with ctx.args, however it does work (read [here](#arguments)). However there's a solution! `options`. On every command, including message commands (so you can reliably use without erroring), there's an `options` object, which is a recursively nested object for your slash command options. For example.

If your interaction looks like this
```js
{
  name: 'thing',
  // ...
  options: [{
    name: 'bam'
    // ...
  }, {
    name: 'boom',
    // ...
  }]
}
```
You `options` object will look like
```js
{
  bam: 'value',
  boom: 'value'
}
```
This is extremely useful for anything that takes more than one argument, because slash command options can be ran out of order :eyes:. Which means no matter if a user does `/thing bam:foo boom:bar` or `/thing boom:bar bam:foo` it'll always turn into { bam: 'foo', bam: 'boo' }.

### Sub-commnads

This options argument also works for sub commands and is basically required if using sub command groups. The value in the object will simply just be another nested object. For example

```js
options: [
  {
    name: 'sub',
    // ... sub command group
    options: [{
      name: 'command',
      // ...
    }]
  }
]
```
Will `options` into
```js
{
  sub: {
    command: 'value'
  }
}
```

Sub command groups will be empty `{}` objects if none of their options are passed, for example `/command sub` will turn into `{ sub: {} }`

## Arguments

`ctx.args` have been attempted to be kept exactly the same in order to work well with simple, existing message commands, this means that `args` will be an array of "things", being that of passed along arguments in order of what was set in `interaction`

For example
```js
.add({
  // ...
  interaction: {
    name: 'hello',
    // ...
    options: [{
      name: 'world',
      type: string // $
    }, {
      name: 'yes',
      type: string
    }]
  },
  exec: (ctx) => {
    ctx.args // read below
  }
})
```
ctx.args in this case will still be an array, however they won't overlap, for example if you run the command `/hello yes:world`, the args will be `['world']`, which can be super underpowered, we suggest using these for commands that already have these arguments setup without super order in mind,

When running `/hello world:foo yes:bar` the args will be `['foo', 'bar']`

This is only like this to work well with existing commands that only rely on the order being held.

### Using advanced args and groups

Using command groups or having advanced arg placement will be terrible for the way `ctx.args` work, so for slash commands that are super advanced, we suggest using the built in `interaction` object.

You can create special slash only commands by defining a property like `onlyInteractions` and using it in a middleware
```js
worker.commands
  .middleware((ctx) => {
    if (ctx.command.onlyInteractions && !ctx.isInteraction) return false
    return true
  })
  .add({
    command: 'HELLO_SLASHCOMMAND', // the name doesn't matter, just make sure it doesn't overlap with existing message commands
    onlyInteractions: true, // makes this a slash only command because of above middleware
    interaction: { /* what was above */ },
    exec: (ctx) => {
      console.log(ctx.interaction.options.find(x => x.name === 'world')?.value)
    }
  })
```
This will make it so that when running `/hello world:foo`, it will log 'foo', and `/hello yes:bar` will log `undefined`.

For super heavy custom slash commands, we recommend splitting your Slash Commands from your normal commands, we still allow for easy adding of `interaction` for super simple message commands that could just use an easy port!

## Custom SlashCommandContext

At the moment even though SlashCommandContext is purely functional, it still has to be replaced via the same method outlined in [how to customize CommandContext](./Command-Handler#custom-commandcontext) except replace `commands.CommandContext` with `commands.SlashCommandContext`, due to a technical limitation we can't combine commands.CommandContext with SlashCommandContext without some really janky code, so instead you can likely just copy and paste but extend by `SlashCommandContext`.

## Express server routing

Coming soon we'll have the ability to use HTTP requests rather than purely websocket based interactions.