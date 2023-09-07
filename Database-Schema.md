User Table
+----------------+---------+---------------------------------------+
| column name    |  type   |               details                 |
+----------------+---------+---------------------------------------+
| id             | int     | primary key, autoincrement            |
| type           | string  |                                       |
| state          | string  |                                       |
| city           | string  |                                       |
| techStack      | string  |                                       |
| bio            | string  |                                       |
+----------------+---------+---------------------------------------+

Admin Table
+------------+---------+---------------------------------------+
| column name|  type   |               details                 |
+------------+---------+---------------------------------------+
| id         | int     | primary key, autoincrement            |
| userId     | int     | foreign key -> User(id)               |
| firstName  | string  |                                       |
| lastName   | string  |                                       |
+------------+---------+---------------------------------------+

Apprentice Table
+---------------------+---------+---------------------------------------+
| column name         |  type   |               details                 |
+---------------------+---------+---------------------------------------+
| id                  | int     | primary key, autoincrement            |
| userId              | int     | foreign key -> User(id)               |
| firstName           | string  |                                       |
| lastName            | string  |                                       |
| level               | int     |                                       |
+---------------------+---------+---------------------------------------+

Company Table
+-------------+---------+---------------------------------------+
| column name |  type   |               details                 |
+-------------+---------+---------------------------------------+
| id          | int     | primary key, autoincrement            |
| userId      | int     | foreign key -> User(id)               |
| address     | string  |                                       |
+-------------+---------+---------------------------------------+

Issue Table
+-------------+---------+---------------------------------------+
| column name |  type   |               details                 |
+-------------+---------+---------------------------------------+
| id          | int     | primary key, autoincrement            |
| companyId   | int     | foreign key -> Company(id)            |
| title       | string  |                                       |
| description | string  |                                       |
| techStack   | string[]|                                       |
+-------------+---------+---------------------------------------+

Subscription Table
+----------------+---------+---------------------------------------+
| column name    |  type   |               details                 |
+----------------+---------+---------------------------------------+
| id             | int     | primary key, autoincrement            |
| employerId     | int     | foreign key -> Company(id)            |
| apprenticeId   | int     | foreign key -> Apprentice(id)         |
| startDate      | datetime|                                       |
| endDate        | datetime|                                       |
| cost           | float   |                                       |
+----------------+---------+---------------------------------------+
