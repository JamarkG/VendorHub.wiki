## Users
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| firstName      | varchar   | not null              |
| lastName       | varchar   | not null              |
| hashedPassword | varchar   | not null              |
| isVendor       | boolean   | not null              |
| companyName    | varchar   | not null              |
| summary        | varchar   | not null              |
| emailAddress   | varchar   | not null, unique      |

## Meetings
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| sendUserId  | integer   | not null, foreign key |
| recUserId   | integer   | not null, foreign key |
| message     | varchar   | not null              |
| approved    | boolean   | not null              |
* sendUserId, recUserId references Users table
<!-- | topicId     | integer   | not null, foreign key | --!>
<!-- * topicId references Topics table --!>

<!-- ## Topics
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | varchar   | not null              | --!>

<!-- ## Messages
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| textField   | text      | not null              |
| meetingId   | text      | foreign key           |
| sendUserId  | integer   | not null, foreign key |
| recUserId   | integer   | not null, foreign key |
* sendUserId, recUserId references Users table --!>
