# The Basics
In the home page we discussed the general structure, here we'll describe some extra options you can use along with this general structure.

## Options

| Property               | Type                | Default            | Description
-------------------------|---------------------|--------------------|------------------------------------------
| token                  | string              | none               | Discord bot token to connect with
| shards                 | number or 'auto'    | 'auto'             | Amount of shards to spawn, leave auto to automatically fetch
| shardsPerCluster       | number              | 5                  | Amount of shards per cluster to spawn
| intents                | number or Intents[] | undefined          | What intents to use, set to `undefined` to use non-priveleged intents and `true` to enable all
| shardOffset            | number              | 0                  | Amount of shards to add after requesting shards
| cache                  | CacheOptions        | Default            | [CacheOptions](./caching#options)
| cacheControl           | CacheControlOptions | None               | [Cache Control](./caching#cache-control)
| log                    | function(string)    | console.log        | Log function supplied with debug messages, set to false to disable internal logging
| ws                     | string              | Default            | Forcefully set WS URL, defaults to one gotten from gateway endpoint

These options are all passed directly to your `new Master(file, OPTIONS)`

## Extra worker functions

You can find methods on the Worker class [here](https://rose.bit.kiwi/classes/worker.html)