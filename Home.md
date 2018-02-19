Welcome to the hotshot wiki!
 <h1>users</h1>

| column name    | data type     | details                  |
| id             | integer       | not null, primary key    |
| username       | string        | not null, indexed        |
| email          | string        | not null, indexed, unique|
| karma          | integer       | not null .               |
| img_url        | string        | not null                 |
| user_location  | string        | not null                 |
| password_digest| string        | not null                 |
| session_token  | string        | not null, indexed, unique|
| created_at     | datetime      | not null                 |
| updated_at     | string        | not null, indexed, unique|

<h1>videos</h1>
| column name    | data type     | details                       |
| id             | integer       | not null, primary key         |
| title          | string        | not null, indexed             |
| user_id        | integer       | not null, indexed, foreign key|
| description    | text          | not null, indexed .           |
| catagory       | integer       | not null, indexed, foreign key|
| votes          | integer       | not null                      |
| video_location | string        | not null                      |
| created_at     | datetime      | not null                      |
| updated_at     | datetime      | not null, indexed, unique     |

<h1>matches</h1>
| column name    | data type     | details                       |
| id             | integer       | not null, primary key         |
| user_id        | integer       | not null, indexed, foreign key|
| matched_id     | integer       | not null, indexed, foreign key|
| created_at     | datetime      | not null                      |
| updated_at     | datetime      | not null, indexed, unique     |


<h1>messages</h1>
| column name    | data type     | details                       |
| id             | integer       | not null, primary key         |
| conversation_id| integer       | not null, indexed, foreign key|
| receiver_id    | integer       | not null, indexed, foreign key|
| sender_id    | integer       | not null, indexed, foreign key|
| content        | text          | not null                      |
| created_at     | datetime      | not null                      |
| updated_at     | datetime      | not null, indexed, unique     |

<h1>conversations</h1>
| column name    | data type     | details                       |
| id             | integer       | not null, primary key         |
| user_id        | integer       | not null, indexed, foreign key|
| created_at     | datetime      | not null                      |
| updated_at     | datetime      | not null, indexed, unique     |


