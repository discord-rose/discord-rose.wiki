# Using the API

Everything to do with the API in Discord-Rose is fairly raw, other than some methods like sending messages to take simpler args, there's no further parsing.

Every API interface is added to what we call `resources`, these resources are on the [`RestManager`](https://rose.js.org/classes/restmanager.html) aka `Worker.api` and `Master.rest`

Current resources:
- [`api.channels`](https://rose.js.org/classes/channelsresource.html)
- [`api.messages`](https://rose.js.org/classes/messagesresource.html)
- [`api.members`](https://rose.js.org/classes/membersresource.html)
- [`api.guilds`](https://rose.js.org/classes/guildsresource.html)
- [`api.users`](https://rose.js.org/classes/usersresource.html)
- [`api.webhooks`](https://rose.js.org/classes/webhooksresource.html)
- [`api.misc`](https://rose.js.org/classes/miscresource.html)

These all have typings so type them out to see what functions there are, for example, here's how to send a message.
```js
worker.api.messages.send(channel_id, 'Hello world!')
```
Or edit a channel
```js
worker.api.channels.edit(channel_id, {
  name: 'new-channel-name'
})
```


For the most part, every paramater is raw Discord, so check out the official Discord docs for what paramaters to pass, (there are typings for parameters too).

## Using the rest outside of clusters

You can also import the `RestManager` which allows you to have access to the `api` without needing to be on a cluster/master process.

```js
const { RestManager } = require('discord-rose')

const rest = new RestManager(TOKEN)

// all of you rest functions are now here!
rest.messages.send('channel_id', 'Hello world!')
```