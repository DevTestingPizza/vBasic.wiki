# Advanced Configuration Guide for v3.0.1+
**In this guide I'll go over every single setting in detail.**

***
## Convars
#### `set vb_enable_pvp false`
_Default: false_

Set this to true if you want to enable PVP/friendly fire on your server. Leaving this set to false will do nothing, it won't _disable_ pvp if that's what you're thinking.

***

#### `set vb_disable_wanted_level false`
_Default: false_

If you set this to true it will enable "Never Wanted" for everyone. Nobody will be able to get a wanted level.

***

#### `set vb_disable_emergency_services false`
_Default: false_

This disables all emergency services from being dispatched if you set this to true. For example, setting a car on fire will not dispatch the fire department. Killing someone will not send an ambulance, and cops won't be dispatched to search for you (if you are wanted and walk past them they will still attack you, they just won't start looking for you when you're in the middle of nowhere). Leaving it false will do nothing.

***

#### `set vb_force_god_mode_enabled false`
_Default: false_

True = God mode enabled for everyone.
False = nothing happens (no, it won't "force disable" god mode for everyone if you set this to false).

***

#### `set vb_enable_welcome_message false`
_Default: false_

Set this to true if you want to send the player a message in chat when they join. The message can be configured using the convar below.

#### `set vb_welcome_message "Hello {player}, welcome to the server!"`
`{player}` will be replaced by the player's display name. You can also use the ^0-^9 color codes when setting this message.

#### `set vb_make_welcome_message_global false`
_Default: false_

If you set this to true, and you also set the `vb_enable_welcome_message` to `true` then it will send the player's welcome message to all online players.

***

#### `set vb_enable_whitelist false`
_Default: false_

Want to enable the whitelist? Set this to true.
If you want to know how to add players to the whitelist (either using IP, Steam ID or license) scroll all the way down to the bottom of this page.

***

#### `set vb_whitelist_kick_message "Sorry, you are not whitelisted!"`
This message will be displayed as kick message to a joining user, who is not on the whitelist. Of course this will only be shown if the whitelist is actually turned on.

***

#### `set vb_enable_crowd_control false`
Set to true if you want to enable the Ped/AI density control.
#### `set vb_enable_traffic_control false`
Set to true if you want to enable the vehicle/traffic density control.
#### `set vb_crowd_density 1.0`
Set the Ped/AI density multiplier (valid options are a number between 0.0 and 1.0)
#### `set vb_traffic_density 1.0`
Set the vehicle/traffic density multiplier (valid options are a number between 0.0 and 1.0)

***

#### `set vb_enable_unlimited_stamina true`
_Default: true_

Enable unlimited stamina (unlimited running without slowing down/losing health) for all players. Setting this to false will disable unlimited stamina (it won't force-disable it, so if you already have another resource/trainer doing this you can set this to false and still have unlimited stamina enabled through that other resource/trainer).

***

#### `set vb_check true`
#### `set vb_debug false`
Don't touch any of these, just add them to your server.cfg file but you shouldn't touch them. Without them the script won't work.

***

#### `start vBasic`
This is obvious, it starts the resource and should be done *AFTER* all the convars are set.

***

## Whitelist Settings
To add users to the whitelist, first enable the whitelist by using the convar above. Next, add the aces for all players.
Here are a few examples:
> **Adding 2 players' IP addresses to the whitelist (ip:127.0.0.1 and ip:192.168.0.2)**
> ```yaml
> add_ace identifier.ip:127.0.0.1 vbasic.whitelisted allow
> add_ace identifier.ip:192.168.0.2 vbasic.whitelisted allow
> ```

> **Adding 2 players' Steam IDs to the whitelist (steam:110000105959047 and steam:1100001073a0689)**
> ```yaml
> add_ace identifier.steam:110000105959047 vbasic.whitelisted allow
> add_ace identifier.steam:1100001073a0689 vbasic.whitelisted allow
> ```

> **Adding 2 players' licenses to the whitelist (license:4510587c13e0b645eb8d24bc104601792277ab98 and license:b79d4f04017adf7edbc227b2dd8252850eae1906)**
> ```yaml
> add_ace identifier.license:4510587c13e0b645eb8d24bc104601792277ab98 vbasic.whitelisted allow
> add_ace identifier.license:b79d4f04017adf7edbc227b2dd8252850eae1906 vbasic.whitelisted allow
> ```


All you need to do is just copy one of those lines and replace (for example) the `license:<license>` part out for the correct license for your users.

***

If you  have any questions, you can comment [here](https://forum.fivem.net/t/release-vbasic-v2-3-basic-server-settings-configuration/46884) or join my discord server [here](https://vespura.com/discord).