# Caching
Discord-Rose comes with caching fully customizable. There is a .cache option in your MasterOptions
## Options

You can see what caching options there are and what they add to the worker, [here](https://rose.js.org/interfaces/cacheoptions.html#channels)

#### Channel type control

`cache.channels` can also take an array of channel types, channel types being `'text', 'voice', 'category'`, only these types of channels will be cached. If left to default/true it will cache every channel type including ones not listen.

## Cache Control

In order to optimize performance, the library offers the ability to only cache properties you really truly need.

We absolutely recommend you do this, because most of the times, you rarely need more than 10% of the properties Discord provides you.

Current the possible to control caches are `.guilds` `.roles` `.channels` and `.members` They can be changed via the MasterOptions.`cacheControl` option

For example, only letting through some cache properties for guilds:

```js
const master = new Master('file.js', {
  // ... rest of MasterOptions
  cacheControl: {
    guilds: ['name', 'owner_id', 'region'] // only will cache these properties
  }
})
```
*Note: all vital information, like ID's and things like role.guild_id, will be maintained no matter what*

Properties that aren't kept that you might want to keep but aren't enabled by default: `role.permissions`, `guild.owner_id`, `channel.permission_overwrites`