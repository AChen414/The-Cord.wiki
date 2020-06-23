# Frontend Routes 
------
Components are organized as follows: 
* `Root`
  * `App`
    * `NavBar`
    * (Main Component)
    * `Footer`

Following Routes will render components in (Main Component):
* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/profile`
  * `User`
* `/@me`
  * `Friends`
* `/@me/:user_id`
  * `FriendChat`
* `/servers/new`
  * `ServerForm`
* `/servers/:server_id/edit`
  * `ServerForm`
* `/servers/:server_id/channels/new`
  * `ChannelForm`
* `servers/:server_id/channels/:channel_id/edit`
  * `ChannelForm`
* `/servers/:server_id/channels/:channel_id`
  * `ChannelMessagesForm`

## Modals
* `ServerForm`
* `ChannelForm`
* `ChannelMessagesForm`