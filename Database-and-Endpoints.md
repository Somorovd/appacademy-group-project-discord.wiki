<img width="1290" alt="concord-schema" src="https://github.com/Somorovd/appacademy-group-project-discord/assets/63130100/70187554-0c74-43c9-ba9d-b7841d0fdc51">


# Session 

* POST /api/auth/login -- login

* GET /api/auth/logout -- logout

* POST /api/auth/signup -- create new account

# Users (PARTIAL CRUD)

* GET /api/users/:userId -- display user info

* GET /api/users -- display all users

# Servers (FULL CRUD)

* GET /api/server/current -- get current user's servers

* GET /api/server/join/:serverId -- join a public server (or redirects to server if already joined)

* GET /api/server/:serverId -- get server info with channels if user is a member of server

* POST /api/server/new -- create a new server

* PUT /api/server/:serverId/edit -- edit server info if owner of server

* DELETE /api/server/:serverId/delete -- delete a server if owner of server

* POST /api/server/:serverId/channels -- create a new channel for a server

* GET /api/server/discover -- get all public servers

# Channels (FULL CRUD *create is listed under servers)

* GET /api/channel/:channelId -- get channel list

* PUT /api/channel/:channelId/edit -- edit a channel's name if owner of server

* DELETE /api/channel/:channelId/delete -- delete a channel if owner of server

# Messages (FULL CRUD)

* GET /api/channel/:channelid/messages -- get channel messages

* POST /api/channel/:channelid/messages -- send new message

* PUT /api/messages/:messageid -- edit message

* DELETE /api/messages/:messageid -- delete message

# Direct Message Chats (PARTIAL CRUD)

* GET /api/communication/current -- get all active DM communications (show users you have DMs with)

* POST /api/communication/new/:userId -- create a new DM communication

* GET /api/communication/user -- get a list of users to create a new DM communication

* GET /api/communication/:communicationId -- get all messages of a DM communication

# Direct Message Messages (FULL CRUD)

* GET /api/socket.io ("chat") -- get direct a newly sent direct messages

* POST /api/socket.io ("chat") -- send new direct message

* PUT /api/socket.io ("chat") - edit direct message

* DELETE /api/socket.io ("chat") -- delete direct message

# Channel Messages (FULL CRUD)

* GET /api/socket.io ("channel") -- get direct a newly sent direct messages

* POST /api/socket.io ("channel") -- send new direct message

* PUT /api/socket.io ("channel") - edit direct message

* DELETE /api/socket.io ("channel") -- delete direct message


