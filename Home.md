# Welcome to the discord-rose wiki!

Here you'll learn all about the internals and how to use discord-rose

You'll probably want this: [docs](https://rose.bit.kiwi)

# Getting started

To get started here's a general structure on how you make a bot in discord-rose.

In discord-rose, we default to clustering, there is no option, at least yet, to remove the master process. Here's an example of some files.

**./master.js**
```js
const { Master } = require('discord-rose')
const path = require('path')

const master = new Master(path.resolve(__dirname, './worker.js'), {
  token: 'BOT TOKEN'
})

master.start()
```
**./worker.js**
```js
const { Worker } = require('discord-rose')

const worker = new Worker()

// At this point worker is just all Discord interaction

worker.on('MESSAGE_CREATE', (message) => {
  console.log(message.content)
})

// Using the CommandHandler

worker.commands
  .add({
    command: 'ping',
    exec: (ctx) => {
      ctx.reply('Pong!')
    }
  })
```

Want to continue learning? Check out the [The Basics](./the-basics)

And the simple part to an advanced library is super easy to use with the [CommandHandler](./command-handler)

## Installing master branch

It is possible to install the latest commits, warning however, these are not guaranteed to be stable.

You can do via `npm i --save discord-rose/discord-rose#build`