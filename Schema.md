# Back-end
https://drawsql.app/hilarios/diagrams/asauna

A task has an array of userIds that can see the task. A user can belong to many tasks. If the task is not public, the createdByUserId must match the Authenticated User ID. If it is public, then the organization can also view this task.

Users belong to many teams, teams have many users.

Projects have many tasks, and tasks belong to one project.

Organizations have many projects and projects belong to one organization.

# Front-end
Will list wireframes and components.