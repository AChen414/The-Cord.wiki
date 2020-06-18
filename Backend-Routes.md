# Backend Routes
-------

## HTML
* `GET /` `StaticPagesController#root`


## API Endpoints

### `users`
* `GET /api/users` - signs up a user


### `session`
* `POST /api/session` - logs in a user
* `DELETE /api/session` - logs out a user

### `servers`
* `POST /api/servers` - creates a new server 
* `PATCH /api/servers/:id` - edits the server info
* `DELETE /api/servers/:id` - deletes the server
* `GET /api/servers` - returns 

### `channels`
* `POST /api/servers/:server_id/channels` - creates a new channel on specified server
* `DELETE /api/servers/:server_id/channels/:id` - deletes a channel 
* `GET /api/servers/:server_id/channels` - returns all channels on specified server
* `PATCH /api/servers/:server_id/channels/:id` - edit/update a channels settings
* `GET /api/servers/:server_id/channels/:id` - returns a channel

### `messages`
* `GET /api/channels/:channel_id/messages` - returns all messages on the channel
* `POST /api/channels/:channel_id/messages` - posts a new message on the channel
* `DELETE /api/channels/:channel_id/messages` - deletes a message
* `PATCH /api/channels/:channel_id/messages` - edits a message
