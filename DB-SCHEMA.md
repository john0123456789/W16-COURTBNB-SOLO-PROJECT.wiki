# DB Diagram
![image](https://user-images.githubusercontent.com/8033523/175617183-a0bd1798-4864-46c6-a3ff-9a1013985a3a.png)

# Users Table

| column name        | data type | details               |
|--------------------|-----------|-----------------------|
| id                 | integer   | not null, primary key |
| username           | string    | not null, unique      |
| email              | string    | not null, unique      |
| hashed_password    | string    | not null              |
| createdAt          | timestamp | not null              |
| updatedAt          | timestamp | not null              |

# Spots

| column name        | data type | details               |
|--------------------|-----------|-----------------------|
| id                 | integer   | not null, primary key |
| userId             | integer   | not null, foreign key |
| address            | varchar   | not null              |
| city               | varchar   | not null              |
| state              | varchar   | not null              |
| country            | varchar   | not null              |
| name               | varchar   | not null              |
| price              | decimal   | not null              |
| createdAt          | timestamp | not null              |
| updatedAt          | timestamp | not null              |

* **userId references Users table**

# Reviews

| column name        | data type | details               |
|--------------------|-----------|-----------------------|
| id                 | integer   | not null, primary key |
| userId             | integer   | not null, foreign key |
| spotId             | integer   | not null, foreign key |
| review             | varchar   | not null              |
| rating             | integer   | not null              |
| createdAt          | timestamp | not null              |
| updatedAt          | timestamp | not null              |

* **userId references Users table**
* **spotId references Spots table**

# Bookings

| column name        | data type | details               |
|--------------------|-----------|-----------------------|
| id                 | integer   | not null, primary key |
| userId             | integer   | not null, foreign key |
| spotId             | integer   | not null, foreign key |
| startDate          | datetime  | not null              |
| endDate            | datetime  | not null              |
| createdAt          | timestamp | not null              |
| updatedAt          | timestamp | not null              |

* **userId references Users table**
* **spotId references Spots table**

# Images

| column name        | data type | details               |
|--------------------|-----------|-----------------------|
| id                 | integer   | not null, primary key |
| spotId             | integer   | not null, foreign key |
| url                | integer   | not null              |
| createdAt          | timestamp | not null              |
| updatedAt          | timestamp | not null              |

* **spotId references Spots table**