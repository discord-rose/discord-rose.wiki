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

## Creating custom events

WIP