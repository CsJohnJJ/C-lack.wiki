# HTML
* GET / StaticPagesController#root
# API Endpoints
* GET /api/users - Returns the member list of channels or dms (UsersController#index)
* POST /api/users - Sign up (UsersController#create)
* PATCH /api/users/:id - Edit current user profile (UsersController#update)
* DELETE /api/users/:id - Delete current user (UsersController#delete)
# Session
* POST /api/session - login/new session (SessionsController#create)
* DELETE /api/session - logout/end session (SessionsController#delete)  
# Channels
* GET /api/channels/:id - Show channel (ChannelsController#show)
* POST /api/channels - Create channel (ChannelsController#create) 
* PATCH /api/channels/:id - Edit channel (ChannelsController#update)
* DELETE /api/channels/:id - Delete Channel (ChannelsController#delete)
# Direct Messages
* GET /api/dms/:id - Show Direct Messages (DMsController#show)
* POST /api/dms - Create Direct Messages (DMsController#create) 
* PATCH /api/dms/:id - Edit Direct Messages (DMsController#update)
* DELETE /api/dms/:id - Delete Direct Messages (DMsController#delete)
# Messages (nested?)
1. Channels
* POST /api/channels/messages - Create message (MessagesController#create)
* GET /api/channels/messages/:id - Show message (MessagesController#show)
* PATCH /api/channels/messages/:id - Edit message (MessagesController#update)
2. Direct Messages
* POST /api/dms/messages - Create message (MessagesController#create)
* GET /api/dms/messages/:id - Show message (MessagesController#show)
* PATCH /api/dms/messages/:id - Edit message (MessagesController#update)
# Memberships (nested?)
1. Channel
* GET /api/:channel_id/memberships - All memberships for a channel (MembershipsController#index)
* POST /api/:channel_id/memberships - Creates membership for a channel (MembershipsController#create)
* DELETE /api/:channel_id/memberships - Delete membership for a channel (MembershipsController#delete)
2. Direct Messages
* GET /api/:dm_id/memberships - All memberships for a DM (MembershipsController#index)
* POST /api/:dm_id/memberships - Creates membership for a DM (MembershipsController#create)
* DELETE /api/:dm_id/memberships - Delete membership for a DM (MembershipsController#delete)

