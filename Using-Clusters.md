# Cross cluster communication

As the bot is clustered, there comes some challenges, like managing things that are simply not apart of the same process.

Introducing Worker`.comms`, .comms is the entry point for all things cluster communication

## Information Functions

### `comms.getGuild(id: Snowflake)`

Fetches a guild from it's clusters cache

*Example*
```js
const guild = await worker.comms.getGuild('399688888739692552')
console.log(guild.name) // JPBBots
```

### `comms.broadcastEval(code: string)` *Note: worker = Worker*

Runs code on every bot cluster, returns an array of responses or errors

### `comms.masterEval(code: string)` *Note: master = Master*

Runs code on the master process

## Utility Functions

### `comms.sendWebhook(id: Snowflake, token: string, data: Message)`

Sends a webhook via the master process, immensely useful if you use webhooks a lot, useful to avoid hitting ratelimits and getting in trouble for it.

## Management Functions

### `comms.destroy()`

Destroys entire bot process by killing the master process

### `comms.log(msg: string)`

Logs a message to the MasterOptions.log

### `comms.restartCluster(id: ClusterID)`

Restarts cluster by it's ID

### `comms.restartShard(id: ShardID)`

Restarts a shard by it's ID

## Custom processes

WIP

## Creating custom events

In this example we will create event that dumps the cache for a guild database entry.

Some of the important properties / methods we have for creation custom events are:

`worker.comms.sendCommand(event: string, data: data) => Promise<returned>`, `worker.comms.tell(event: string, data: data) => void`

`master.sendToAll(event: string, data: data) => Promise<returned[]>`, `master.tellAll(event: string, data: data) => void[]`

`worker.handler => EventEmitter`

`tell` events are made for one way transmission, while `command`s are used to expect a response

We can use these to create a guild dump event named `GUILD_DUMP`

**In your master file**
```js
const master = new Master(...)

master.handlers.on('GUILD_DUMP', (data) => { // adds for event GUILD_DUMP 
  // Data will look like this { id: GUILD_ID }
  this.tellAll('GUILD_DUMP', { id: data.id }) // sends to all workers
})
```

**Using this event in your worker**
```js
const worker = new Worker()

worker.comms.on('GUILD_DUMP', (data) => { // on this event
  worker.db.cache.delete(data.id) // removes cache
})
```

And running this event from the worker like such:
```js
worker.comms.tell('GUILD_DUMP', { id: guild.id })
```

### Using commands instead of tell

With commands, they expect a response, this is done via the respond(data: returned) second parameter on events, like if we want to fetch a specific thing from the master:

```js
const thing = 'abc'

master.handlers.on('GET_THING', (data, respond) => {
  if (data === true) return respond(thing) // responds to the event with this data
  respond({ error: 'Error message' }) // can also throw errors back on the worker
})
```

And in the worker:
```js
const thing = await worker.comms.sendCommand('GET_THING', true)
console.log(thing) // 'abc'
```