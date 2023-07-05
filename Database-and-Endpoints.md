<img width="1290" alt="concord-schema" src="https://github.com/Somorovd/appacademy-group-project-discord/assets/63130100/70187554-0c74-43c9-ba9d-b7841d0fdc51">


# Session 

* GET /api/session -- get current user

* POST /api/session -- login

* DELETE /api/session -- logout

# Users (PARTIAL CRUD)

* POST /api/users -- signup

* PUT /api/users/:userid -- edit profile

# Servers (FULL CRUD)

* GET /api/servers -- get all servers (public servers)

* GET /api/server/current -- get current user's servers

* POST /api/servers -- create server

* PUT /api/servers/:serverid -- edit server

* DELETE /api/servers/:serverid -- delete server

# Channels (PARTIAL CRUD)

* GET /api/servers/:serverid/channels -- get channel list

* POST /api/servers/:serverid/channels -- create new channel in server

# Messages (FULL CRUD)

* GET /api/channel/:channelid/messages -- get channel messages

* POST /api/channel/:channelid/messages -- send new message

* PUT /api/messages/:messageid -- edit message

* DELETE /api/messages/:messageid -- delete message

# ActiveCommunication (PARTIAL CRUD)

* GET /api/communication/current

# DirectMessages (FULL CRUD)

* GET /api/communication/:communicationId -- get direct messages

* POST /api/communication/:communicationId -- send new direct message

* PUT /api/dms/:dmid -- edit direct message

* DELETE /api/dms/:dmid-- delete direct message

