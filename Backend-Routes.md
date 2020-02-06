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
# Messages (not sure if messages are nested or not)
* POST /api/channels/messages - Create message (MessagesController#create)
* GET /api/channels/messages/:id - Show message (MessagesController#show)
* PATCH /api/channels/messages/:id - Edit message (MessagesController#update)
