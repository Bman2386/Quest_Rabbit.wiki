## `Users`
| Column Name     | Data Type | Details                 |
|-----------------|-----------|-------------------------|
| ID              | Integer   | Primary Key             |
| User_name       | string    | not null, index, unique |
| Adventurer      | boolean   | not null                |
| Password Digest | string    | not null                |
| Session Token   | string    | not null, index, unique |
| timestamps      | datetime  |                         |

* Index on, `user_name, unique: true`
* Index on, `session_token`, unique: true

## `Quests`
| Column Name  | Data Type | Details               |
|--------------|-----------|-----------------------|
| ID           | Integer   | Primary Key           |
| Quest_name   | string    | not null, index       |
| Category_id  | string    | not null, foreign key |
| Details      | string    | not null              |
| Creator_Id   | integer   | not null, foreign key |
| Start_time   | integer   | not null              |
| Completed    | boolean   | not null              |
| Adventurer_id| integer   |                       |

* Index on, `Quest_name`

## Adventurer Details (Bonus)
| Column Name   | Data Type | Details               |
|---------------|-----------|-----------------------|
| ID            | Integer   | Primary Key           |
| Adventurer_id | integer   | not null, index       |
| pitch         | integer   | not null              |
| Category_id   | integer   | not null, foreign key |
| Reviews_id    | integer   | not null, foreign key |

* Index on, Adventurer_id

## `Reviews`
| Column Name   | Data Type | Details               |
|---------------|-----------|-----------------------|
| ID            | Integer   | Primary Key           |
| Adventurer_id | integer   | not null, foreign key |
| Reviewer_id   | integer   | not null, foreign key |
| Body          | string    | not null              |
| Quest_id      | integer   | not null              |

## `Categories`
| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| ID             | integer   | Primary Key           |
| Category_Name  | string    | not null, unique true |
| Ex_Description | string    | not null              |
