# /
Takes us to the homepage of Asauna. If they are not logged in, the button will show "login", else, it will redirect to the default :workspaceId url.

# /login
Pops up a modal to for user log in that also has an option to sign up.

# /create-account
Try Asauna for free.

# /pricing
Dummy pricing screen.

# /:workspaceId
If logged in, any wrong URL will redirect to the Asauna app home page which is the above url.

# /:workspaceId/tasks
Shows all the tasks that is assigned to the logged in user.

# /:workspaceId/tasks/:taskId
Brings up a slide in menu from the right and shows the task. If the owner of the task matches the logged in user, they may Update and Delete it.

# /:workspaceId/overview
Allows creation of new projects, adding members and setting the description of the workspace.

# /:workspaceId/projects/progress
Shows the progress and status of this project. Add or update status on the project.

# /:workspaceId/projects/progress/:progressId
View the progress. If the owner of the progress or admin, can edit the status.