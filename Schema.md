# Users
| column name          | data type   | details                   |
| -------------------- | ----------- | ------------------------- |
| id                   | INTEGER     | not null, PK              |
| email                | STRING(255) | not null, unique          |
| username             | STRING(32)  | not null, unique          |
| hashPassword         | STRING(60)  | not null                  |
| imageUrl             | STRING(255) |                           |
| displayBackgroundUrl | STRING(255) |                           |
| pronouns             | STRING(255) |                           |
| status               | STRING(255) |                           |
| roles                | STRING(255) |                           |
| departmentOrTeam     | STRING(255) |                           |
| aboutMe              | TEXT        |                           |
| createdAt            | DATE        | not null                  |
| updatedAt            | DATE        | not null                  |

# Teams
| column name | data type                | details          |
| ----------- | ------------------------ | ---------------- |
| id          | INTEGER                  | not null, PK     |
| name        | STRING(32)               | not null, unique |
| userIds     | ARRAY(DataTypes.INTEGER) | FK               |
| workspaceId | INTEGER                  | not null, FK     |

# Workspaces
| id       | INTEGER                  | not null, PK     |
| -------- | ------------------------ | ---------------- |
| name     | STRING(32)               | not null, unique |
| ownerId  | INTEGER                  | not null, FK     |
| adminIds | ARRAY(DataTypes.INTEGER) | FK               |
| userIds  | ARRAY(DataTypes.INTEGER) | FK               |

# Tasks
| id               | INTEGER                  | not null, PK     |
| ---------------- | ------------------------ | ---------------- |
| name             | STRING(255)              | not null, unique |
| description      | TEXT                     |                  |
| dueDate          | DATE                     |                  |
| status           | STRING(32)               |                  |
| sectionId        | INTEGER                  | not null, FK     |
| sectionListOrder | INTEGER                  |                  |
| followerIds      | ARRAY(DataTypes.INTEGER) | not null, FK     |
| isPublic         | BOOLEAN                  | not null         |
| priority         | STRING(32)               |                  |
| taskId           | INTEGER                  |                  |
| listOrderSubTask | INTEGER                  |                  |

# Projects
| id      | INTEGER     | not null, PK     |
| ------- | ----------- | ---------------- |
| name    | STRING(255) | not null, unique |
| ownerId | INTEGER     | not null, FK     |
| teamId  | INTEGER     | FK               |

# Sections
| id        | INTEGER    | not null, PK     |
| --------- | ---------- | ---------------- |
| name      | STRING(32) | not null, unique |
| listOrder | INTEGER    | not null         |
| projectId | INTEGER    | not null, FK     |

# Progress
| id          | INTEGER                 | not null, PK     |
| ----------- | ----------------------- | ---------------- |
| title       | STRING(255)             | not null, unique |
| status      | STRING(32)              |                  |
| ownerId     | INTEGER                 | not null, FK     |
| attachments | ARRAY(DataTypes.STRING) |                  |
| summary     | TEXT                    |                  |
| projectId   | INTEGER                 | not null, FK     |

# Comments
| id        | INTEGER | not null, PK |
| --------- | ------- | ------------ |
| message   | TEXT    | not null     |
| taskId    | INTEGER | not null, FK |
| commentId | INTEGER | FK           |

A task has an array of userIds that can see the task. A user can belong to many tasks. If the task is not public, the createdByUserId must match the Authenticated User ID. If it is public, then the organization can also view this task.

Users belong to many teams, teams have many users.

Projects have many tasks, and tasks belong to one project.

Workspaces have many projects and projects belong to one workspace.

# Front-end
Will list wireframes and components.