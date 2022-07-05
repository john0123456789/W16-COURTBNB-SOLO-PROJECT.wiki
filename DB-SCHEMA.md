# DB Diagram
![image](https://user-images.githubusercontent.com/8033523/177254133-0ebb8785-feeb-4b0b-9a56-862cd4a9d256.png)

# Users Table

| column name        | data type | details               |
|--------------------|-----------|-----------------------|
| id                 | integer   | not null, primary key |
| username           | string    | not null, unique      |
| email              | string    | not null, unique      |
| hashed_password    | string    | not null              |
| createdAt          | timestamp | not null              |
| updatedAt          | timestamp | not null              |

# Courts

| column name        | data type | details               |
|--------------------|-----------|-----------------------|
| id                 | integer   | not null, primary key |
| userId             | integer   | not null, foreign key |
| description        | varchar   | not null              |
| address            | varchar   | not null              |
| city               | varchar   | not null              |
| state              | varchar   | not null              |
| country            | varchar   | not null              |
| name               | varchar   | not null              |
| price              | decimal   | not null              |
| image              | varchar   | not null              |
| createdAt          | timestamp | not null              |
| updatedAt          | timestamp | not null              |

* **userId references Users table**

# Reviews

| column name        | data type | details               |
|--------------------|-----------|-----------------------|
| id                 | integer   | not null, primary key |
| userId             | integer   | not null, foreign key |
| courtId            | integer   | not null, foreign key |
| review             | varchar   | not null              |
| rating             | integer   | not null              |
| createdAt          | timestamp | not null              |
| updatedAt          | timestamp | not null              |

* **userId references Users table**
* **courtId references Courts table**
