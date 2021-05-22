# Voice Support

While there is no native support for voice in discord-rose, yet and likely not anytime in the near future, using the [@discordjs/voice](https://www.npmjs.com/package/@discordjs/voice) package, you can easily adapt it to the internal gateway on discord-rose.

We recommend following [this guide](https://github.com/discordjs/voice/tree/main/examples/basic) on how to get DJS voice working.

To achieve the adaption, you pass the property `adapterCreator` to `joinVoiceChannel`, this is used on the above example so simply just replace the djs adapter with this adapter code:

```js
const connection = Voice.joinVoiceChannel({
  channelId: channel.id,
  guildId: channel.guild_id,
  // add adapter
  adapterCreator: (methods) => {
    const voiceServerUpdate = (data) => {
      methods.onVoiceServerUpdate(data)
    }

    const voiceStateUpdate = (data) => {
      methods.onVoiceStateUpdate(data)
    }

    this.worker.on('VOICE_SERVER_UPDATE', voiceServerUpdate)
    this.worker.on('VOICE_STATE_UPDATE', voiceStateUpdate)

    Voice.entersState(player, Voice.AudioPlayerStatus.Idle, 30e3)
      .then(() => {
        connection.destroy()
      })

    return {
      sendPayload: (data) => {
        return this.worker.guildShard(channel.guild_id).ws._send(data)
      },
      destroy: () => {
        this.worker.off('VOICE_SERVER_UPDATE', voiceServerUpdate)
        this.worker.off('VOICE_STATE_UPDATE', voiceStateUpdate)
      }
    }
  }
})
```
*Special thanks to [@ParmesanLinguin](https://github.com/ParmesanLinguin) for writing the adapter code*

Here's the above adapter code in TypeScript: [gist](https://gist.github.com/jpbberry/3b48029bb5dd596ce2e1c3d8c43093e1)