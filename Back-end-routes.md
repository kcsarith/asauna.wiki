# /api/users
1. GET fetches all users and returns their data.
2. POST creates a new user.

## /api/users/:userId
1. GET fetches data from user with the id params.
2. PATCH updates that user
3. DELETE

# /api/organizations
1. GET fetches all organizations and returns their data.
2. POST creates a new organization.

## /api/organizations/:organizationId
1. GET fetches data from an organization with the params.
2. PATCH updates that organization
3. DELETE

## /api/organizations/:organizationId/teams
1. GET fetches data from all teams within an organization with the params.
2. POST ucreates a new team for an organization.

## /api/organizations/:organizationId/teams/:teamId
3. DELETE

# /api/teams
1. GET fetches all teams and returns their data.

# /api/projects

# /api/tasks

## /api/tasks/:taskId/comments

# /api/comments
1. GET fetches all comments, replies and returns their data.
2. POST creates a new comment.

## /api/comments/:commentId
1. GET fetches data from comment with the id params and it's replies.
2. PATCH updates that comment
3. DELETE

## /api/comments/:commentId/reply
1. POST adds reply to a comment.

## /api/comments/:commentId/reply/:replyId
1. GET Gets the reply as well as its parent comment
2. PATCH update that reply
3. DELETE
