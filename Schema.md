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

## **`leagues`**

| Column Data | data type | details       |
|-------------|-----------|---------------|
| id          | int       | pk, increment |
| name        | varchar   | not null      |

## **`league_members`**

| Column Data | data type | details    |
|-------------|-----------|------------|
| league_id   | int       | foreignkey |
| user_id     | int       | foreignkey |

Ref: league_id > leagues.id
Ref: user_is > users.id

## **`players`**

| Column Data | data type | details                |
|-------------|-----------|------------------------|
| id          | int       | primary key, increment |
| name        | varchar   | not null               |
| position    | varchar   | not null               |
| ppg         | float     | not null               |
| assists     | float     | not null               |
| rebounds    | float     | not null               |
| photo       | text      |                        |
| team_photo  | text      |                        |



## **`user_teams`**

| Column Data | data type | details                |
|-------------|-----------|------------------------|
| id          | int       | primary key, increment |
| user_id     | int       | not null, foreignkey   |
| player_id   | int       | not null, foreignkey   |
| name        | varchar   | not null               |
| league_id   | int       | not null, foreignkey   |

Ref: user_id > users.id
Ref: player_id > players.id
Ref: league_id > leagues.id

## **`user_player_card`**

| Column Data | data type | details                |
|-------------|-----------|------------------------|
| id          | int       | primary key, increment |
| user_id     | int       | not null, foreignkey   |
| player_id   | int       | not null, foreignkey   |
| league_id   | int       | not null, foreignkey   |  
| team_id     | int       | not null, foreignkey  |

Ref: user_id > users.id
Ref: player_id > players.id
Ref: league_id > leagues.id
Ref: team_id > teams.id
Unique: (player_id, league_id)

## **`team_comments`**

| Column Data | data type | details                |
|-------------|-----------|------------------------|
| id          | int       | primary key, increment |
| author_id   | int       | not null, foreignkey   |
| team_id     | int       | not null, foreignkey   |
| comment     | varchar   | not null               |

Ref: author_id > users.id
Ref: team_id > user_teams.id

## **`team_likes`**

| Column Data         | data type | details              |
|---------------------|-----------|----------------------|
| user_team_id        | int       | not null, foreignkey |
| author_id           | int       | not null, foreignkey |

Ref: user_team_id > user_teams.id
Ref: author_id > author.id
