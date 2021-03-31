# We love typescript
And of course the entire library is made in TypeScript.

So here's how to make a bot with typescript, how to add your custom typings etc.

You can easily add types by declaring a module change to `discord-rose/dist/typings/lib`

For examples;

```ts
declare module 'discord-rose/dist/typings/lib' {
  // Really nice, changing the worker in all instances
  // Like if you have your own class you want to be globally typed
  type worker = MyWorkerClass

  // These two are nice for middleware stuff
  // Adding an option to CommandOptions
  interface CommandOptions {
    test?: boolean
  }
  // Adding a function to CommandContext
  interface CommandContext {
    func: (thing: string) => ...
  }
}
```

## Separate command files
```ts
import { CommandOptions } from 'discord-rose'

export default {
  command: 'help',
  aliases: ['h'],
  exec: (ctx) => {
    // ...
  }
} as CommandOptions // this will add all of the types!
```
And these files are yours to load right into the worker.commands

## Adding ThreadEvents

```ts
declare module 'discord-rose/dist/clustering/ThreadComms' {
  interface ThreadEvents {
    EVENT_NAME: {
      send: SEND_DATA_TYPE
      receive: RECEIVE_DATA_TYPE // or null for a TELL
    }
    // for example
    DUMP_GUILD: { // dumping guild data
      send: Snowflake
      receive: null
    }
  }
}
```
How to actually implement these events are on [here](./using-clusters#creating-custom-events)

## Adding extended CommandContext

You can do so via the first /lib setting. But use an extension instead, like so;
```ts
declare module 'discord-rose/dist/typings/lib' {
  interface CommandContext extends NewCommandContext {}
}
```
[How to implement](./Command-Handler#custom-commandcontext)