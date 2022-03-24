Database Schema

<img src="https://github.com/Breadsandwich/quick-bnb_capstone/blob/main/images/cheap-bnb_dbdiagram.png">

# Users
| column name    | data type     | details          |
|----------------|---------------|------------------|
| id             | integer       | not null, pk     |
| username       | string(50)    | not null, unique |
| email          | string(255)   | not null, unique |
| hashedPassword | binary string | not null         |
| image  | varchar |         |


<br />

# spots
| column name | data type | details                |
|-------------|-----------|------------------------|
| id          | integer   | not null, pk           |
| user_ id          | integer   | not null, foreign key (User)           |
| spotName          | varchar | not null           |
| description          | varchar | not null           |
| address          | varchar | not null          |
| city          | varchar | not null         |
| state          | varchar | not null          |
| price          | decimal | not null           |
| guest_limit          | integer | not null           |
| createdAt          | timestamp| not null          |
| updatedAt          | timestamp   | not null           |


<br />

# reviews
| column name  | data type   | details            |
|--------------|-------------|--------------------|
| id           | integer     | not null, pk       |
| spot_id          | integer   | not null, foreign key (spot)           |
| user_id          | integer   | not null, foreign key (user)           |
| review          | text   | not null           |
| rating          | int   | not null           |
| createdAt          | timestamp| not null          |
| updatedAt          | timestamp   | not null           |

<br />

# images
| column name | data type | details                |
|-------------|-----------|------------------------|
| id          | integer   | not null, pk           |
| spot_id          | integer   | not null, foreign key (spot)           |
| url          | varchar   | not null          |


<br />

# bookings
| column name | data type   | details                |
|-------------|-------------|------------------------|
| id          | integer     | not null, pk           |
| spot_id          | integer   | not null, foreign key (spot)           |
| user_id          | integer   | not null, foreign key (user)           |
| startDate          | varchar   | not null          |
| endDate          | varchar   | not null          |
| guests          | interger   | not null          |
| createdAt          | timestamp| not null          |
| updatedAt          | timestamp   | not null           |

<br />


