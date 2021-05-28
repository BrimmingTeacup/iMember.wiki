# Database Schema

***
## `users`
|column name | data type | details |
| ---------- | --------- | ------- |
| id         | integer   | not null, pk |
| username   | string    | not null, unique |
| email      | string    | not null, indexed, unique |
| created_at | datetime  | not null | 
| updated_at | datetime  | not null | 
| hashed_password | string | not null | 

* index on `email, unique: true`

## `lists`
|column name | data type | details |
| ---------- | --------- | ------- |
| id         | integer   | not null, pk |
| name       | string    | not null | 
| user_Id     | integer    | not null, fk |
| created_at | datetime  | not null | 
| updated_at | datetime  | not null | 

* `userId` references `users` table

## `tasks`
|column name | data type | details |
| ---------- | --------- | ------- |
| id         | integer   | not null, pk |
| content    | string    | not null |
| list_Id     | integer   | not null, fk |
| user_Id     | integer   | not null, fk |
| dueDate    | datetime  | |
| startDate  | datetime  | |
| priority   | boolean   | not null |
| repeat     | boolean   | not null | 
| location   | string    | | 
| created_at | datetime  | not null | 
| updated_at | datetime  | not null | 

* `listId` references `lists` table
* `userId` references `users` table



![](https://github.com/BrimmingTeacup/iMember/blob/main/database_schema.jpg)
