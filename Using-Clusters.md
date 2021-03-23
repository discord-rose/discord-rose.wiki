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

### `comms.getStats()`

Returns an array of cluster stats, which are structured like so:
```ts
{
  cluster: {
    id: string,
    memory: number, // in bits
    uptime: number // in ms
  },
  shards: {
    id: number,
    ping: number,
    guilds: number,
    state: ConnectState // 0 = Disconnected, 1 = Connecting, 2 = Connected
  }[] // array of these for each shard on cluster
}[] // array of every cluster
```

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

Creating custom processes are pretty simple yet extremely powerful.

To create a custom process, simply do `master.spawnProcess(name: string, fileName: string)` (`name` is used for logs)

This will spawn and start the cluster in a similar fashion to normal bot clusters, however they won't be added to the Master's cluster list so they aren't recognized as normal bot clusters.

In said `fileName` you can do whatever you want, it will simply just work. Be careful to make a running process because if the process just closes it'll just restart. You can also access the above `comms`, that will be covered below.

A simple example

**/master.js**
```js
// master code

master.spawnProcess('api', path.resolve(__dirname, './api.js'))
```
**/api.js**
```js
// whatever your heart desires!
const app = express()

app.get('/', (req, res) => {
  res.json({ hello: 'world' })
})

app.listen(3000) // for example
```
However custom processes can get exponentially more powerful because they can have access to the above `comms` methods, by importing `Thread`. Thread is the basis of Worker.comms, (so you don't need to do .comms when invoking it directly). Like so:

**/api.js**
```js
// for this example we'll create a guild fetching endpoint
const { Thread } = require('discord-rose') // the aforementioned thread class

const comms = new Thread()

// express endpoint
app.get('/:id', async (req, res) => {
  const guild = await comms.getGuild(req.params.id)
  res.json(guild)
})
```
And bam, you have direct access to your bots cache from your custom process.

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

master.handlers.on('GUILD_DUMP', (cluster, data) => { // adds for event GUILD_DUMP 
  // Data will look like this { id: GUILD_ID }
  master.tellAll('GUILD_DUMP', { id: data.id }) // sends to all workers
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

master.handlers.on('GET_THING', (cluster, data, respond) => {
  if (data === true) return respond(thing) // responds to the event with this data
  respond({ error: 'Error message' }) // can also throw errors back on the worker
})
```

And in the worker:
```js
const thing = await worker.comms.sendCommand('GET_THING', true)
console.log(thing) // 'abc'
```