### `users` 
* GET `/api/users/:id` - return a user's profile information show page
* POST `/api/users` - sign up a user

### `session` 
* POST `/api/session` - login in a user
* DELETE `/api/session` - log out a user

### `servers` 
* GET `/api/servers` - show all servers from current user
* GET `/api/servers/:id` - show specific server with server id
* POST `/api/servers/` - create a new server
* PATCH `/api/servers/:id` - update server information
* DELETE `/api/servers/:id` - delete server

### `channel` 
* GET `/api/servers/:id/channels` - show all channel from current server
* GET `/api/servers/:id/channels/:channel_id` - show specific channel within a server
* POST `/api/servers/:id/channels/` - create a new channel
* PATCH `/api/servers/:id/channels/` - update channel
* DELETE `/api/servers/:id/channels/` - delete channel

### `messages`
* GET `/api/messages` - show all of current user's messages in the text channel
* POST `/api/messages` - send new message
* PATCH `/api/messages/:id` - edit message
* DELETE `/api/messages/:id` - delete message
