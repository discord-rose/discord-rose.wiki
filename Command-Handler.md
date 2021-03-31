# Command Handler

You obviously don't need to use it, but Discord-Rose has a built in command handler as there's a distinct lack of classes with methods. This can be confusing at times, however with commands, a special CommandContext is passed along to your command. Here's how to use the command handler:

```js
const worker = new Worker()

worker.commands
  .prefix('!')
  .add({
    command: 'hello',
    aliases: ['h'] // you can also add aliases!
    exec: (ctx) => {
      ctx.reply('World!') // replies inline
    }
  }) // you can daisy chain .add()
  .add({
    command: 'test',
    exec: (ctx) => {
      ctx.delete() // delete's the invoking message
      ctx.send(':evilpepe: bye bye message') // sends a message in the same channel
    }
  })
```

*`.command` and .`aliases`[] can also be RegExp statements*

*`.prefix()` can also take an array of prefixes*

## Command Handler Options

Command handler options can be set via the CommandHandler.options(opts) method *which can be daisy chained*

The options are

| Option                    | Type                               | Default | Description
|---------------------------|------------------------------------|---------|----------
| `.default`                | [CommandOptions](#command-handler) | none    | Sets the default properties, other than .exec, .command, .aliases, useful for [middlewares](#middlewares)
| `.bots`                   | boolean                            | false   | Whether bots can run commands
| `.mentionPrefix`          | boolean                            | true    | Whether or not to use @Bot as a default additional prefix
| `.caseInsensitivePrefix`  | boolean                            | true    | Whether or not the prefix is case insensitive
| `.caseInsensitiveCommand` | boolean                            | true    | Whether or not the command is case insensitive

For example

```js
worker.commands
  .options({
    bots: true
  })
  .add({...})
```
Will allow for bots run commands

## Middlewares

CommandHandler comes with the .middleware() function which can be daisy chained as well.
This will make this function run everytime before a command is executed, which should return a boolean about whether or not the command should run.

You can also `throw new Error('message')` to send an error via traditional error logging.

Middleware functions are supplied with ctx, here's an example of usage

#### Admin locked commands

```js
worker.commands
  .middleware((ctx) => {
    if (ctx.command.adminOnly) {
      if (!isAdmin(ctx.message.author)) return false // return false because they're not an admin

      // or you can tell the user

      if (isAdmin(ctx.message.author)) {
        throw new Error("You're not an admin!") // responds to user with message
      }
    }

    return true // return true to allow execution of command
  })
  .add({ // for example a restart command should be admin only
    command: 'restart',
    exec: () => process.exit(), 
    adminOnly: true // set this custom property
  })
```

The usage for middlewares are essentially infinite, you can do anything from admin locks to cooldowns without repeating code.

### In-house middlewares

Here are some in-house made middlewares made by the same people making this library.

- [Cooldown](https://npmjs.com/@discord-rose/cooldown-middleware) Adds the ability to add individual cooldown timers to your code.
- [Permissions](https://npmjs.com/@discord-rose/permissions-middleware) Adds the ability to check if your bot or the user running a command has required permissions
- [Flags](https://npmjs.com/@discord-rose/flags-middleware) Adds the parsing of simple CLI esc command flags, like `!hello --world` will add ctx.flags = { world: true }
- [Admin lock](https://npmjs.com/@discord-rose/admin-middleware) Super simple, and definitely easy to do yourself, but a built in admin middleware

*And more to come! Have any ideas? Let us know in the issues tab*

## Current CommandContext methods/properties:

| Name              | Description
| ----------------- | --------------------------------------------
| `.command`        | Original command options
| `.worker`         | Worker object
| `.args`           | Array of arguments after the initial command
| `.guild`          | Guild (if in cache) where the message was ran
| `.channel`        | Channel (if in cache) where the message was ran
| `.member`         | Member who ran the command
| `.me`             | Bot's member within the executing guild
| `.prefix`         | The prefix the command was ran with
| `.reply(msg)`     | Replies inline to the messaege
| `.send(msg)`      | Sends a message to the same channel
| `.dm(msg)`        | DM's the user who ran the command
| `.sendFile(file)` | Sends a file to the channel, file being `{ name: 'name.ext', buffer: Buffer }`
| `.typing()`       | Starts typing in the executing channel
| `.delete()`       | Deletes the invoking command
| `.hasPerms(perm)` | Whether or not the invoking user has `perm` (doesn't work well if role/guild cache is off)
| `.myPerms(perm)`  | Whether or not the bot has `perm` (doesn't work well if role/guild cache is off)
| `.embed`          | Starts the embed creation process, shown below:

### CommandContext Embeds

```js
ctx.embed // creates a new embed
  .title('Embed title')
  .description('Embed description')
  .send() // sends back to the context telling it to send
```
There are other functions for embeds, check the typings.

### Custom Prefix

The `CommandHandler.prefix()` method can also take an (optionally async) method to decide prefixes depending on the data in the message. For example a per-guild prefix:
```js
worker.commands
  .prefix(async message => {
    const prefix = await DB.collection('prefixes').get(message.guild_id)

    return prefix
  })
```

### Custom error handling

The `CommandHandler.error((ctx, error) => void)` method can also take a function for handling errors within commands.

For example
```js
worker.commands
  .error((ctx, error) => {
    // handle error
    ctx.reply(`Oops! I got an error: ${error.message}`)
  })
```
The default will just log the error and send back an embed with the error message.

### Custom CommandContext

You can set a custom CommandContext by extending the current CommandContext and setting `worker.commands.CommandContext` to the new class, for example;
```js
const { CommandContext } = require('discord-rose')

class NewCommandContext extends CommandContext {
  // Be careful not mess with the constructor as they're set paramaters.
  foo () {
    return 'bar'
  }
}

worker.commands.CommandContext = NewCommandContext

worker.commands.add({
  ...,
  exec: (ctx) => {
    ctx.foo() // bar
  }
})
```
[How to change the typings to the new CommandContext](./In-TypeScript#adding-extended-commandcontext)