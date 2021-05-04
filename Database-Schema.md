## Users
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| firstName      | varchar   | not null              |
| lastName       | varchar   | not null              |
| hashedPassword | varchar   | not null              |
| company        | varchar   | not null              |
| summary        | varchar   | not null              |
| url            | varchar   | not null              |
| LinkedIn       | varchar   | unique                |
| emailAddress   | varchar   | not null, unique      |

## Meetings
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| sendUserId  | integer   | not null, foreign key |
| recUserId   | integer   | not null, foreign key |
| topicId     | integer   | not null, foreign key |
* sendUserId, recUserId references Users table
* topicId references Topics table

## Topics
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | varchar   | not null              |

## Messages
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| textField   | text      | not null              |
| meetingId   | text      | foreign key           |
| sendUserId  | integer   | not null, foreign key |
| recUserId   | integer   | not null, foreign key |
* sendUserId, recUserId references Users table
