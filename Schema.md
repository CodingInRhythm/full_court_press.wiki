# Database Schema

## **`users`**

| Column Data     | data type | details                |
|-----------------|-----------|------------------------|
| id              | int       | primary key, increment |
| first_name      | varchar   | not null               |
| last_name       | varchar   | not null               |
| username        | varchar   | not null, unique       |
| hashed_password | varchar   | not null, unique       |
| created_at      | timestamp | not null               |

## **`players`**

| Column Data | data type | details                |
|-------------|-----------|------------------------|
| id          | int       | primary key, increment |
| owner       | int       | not null, foreignkey   |
| name        | varchar   | not null               |
| position    | varchar   | not null               |
| ppg         | float     | not null               |
| assists     | float     | not null               |
| rebounds    | float     | not null               |
| photo       | text      |                        |
| team_photo  | text      |                        |

Ref: owner > user.id

## **`user_team`**

| Column Data | data type | details                |
|-------------|-----------|------------------------|
| id          | int       | primary key, increment |
| user_id     | int       | not null, foreignkey   |
| player_id   | int       | not null, foreignkey   |
| name        | varchar   | not null               |

Ref: user_id > users.id
Ref: player_id > players.id

## **`user_player_card`**

| Column Data | data type | details                |
|-------------|-----------|------------------------|
| id          | int       | primary key, increment |
| user_id     | int       | not null, foreignkey   |
| player_id   | int       | not null, foreignkey   |

Ref: user_id > users.id
Ref: player_id > players.id

## **`card_comments`**

| Column Data | data type | details                |
|-------------|-----------|------------------------|
| id          | int       | primary key, increment |
| author_id   | int       | not null, foreignkey   |
| card_id     | int       | not null, foreignkey   |
| comment     | varchar   | not null               |

Ref: author_id > users.id
Ref: card_id > user_player_card.id

## **`card_likes`**

| Column Data         | data type | details              |
|---------------------|-----------|----------------------|
| user_player_card_id | int       | not null, foreignkey |
| author_id           | int       | not null, foreignkey |

Ref: user_player_card_id > user_player_card.id
Ref: author_id > author.id
