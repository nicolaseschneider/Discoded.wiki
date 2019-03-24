# HTML
* GET / StaticPagesController#root
# API Endpoints
 ## users
 * GET /api/users/:id - returns the user info for the user: username, user info, profile image and mutual servers.
 * POST /api/users - sign up

 ## session
 * POST /api/session - log in
 * DELETE /api/session - log out

 ## SERVERS
 * GET /api/servers - returns a list of servers (based on the current user/memberships -  servers also can be searched for) includes profile 
   image and name
 * GET /api/servers/:id - returns a server and associated information (users/channels)
 * POST /api/servers - creates a new server(should also generate an invite code)
 * PATCH /api/servers/:id - updates a server
 * DELETE /api/servers/:id - delete a server

 ## CHANNELS
 * GET /api/servers/:server_id/channels - returns a list of channels (based on current server)
 * GET /api/servers/:server_id/channels/:id - returns information held on the channel (posts/users)
 * POST /api/servers/:server_id/channels - create a channel
 * PATCH /api/servers/:server_id/channels/:id - update a channel
 * DELETE /api/servers/:server_id/channels/:id - delete a channel
 * GET /api/channels/@me - returns all DM channels
 * GET /api/channels/@me/:id - returns information held on the channel (posts)

 ## POSTS
 * GET /api/posts - returns a collection of posts based on the channel
 * POST /api/posts - post a post
 * DELETE /api/posts/:id - delete a post
 * PATCH /api/posts/:id - edit a post
 


