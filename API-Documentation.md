# Backend Routes

## Auth

- GET /api/auth
    - Authenticate user
- POST /api/auth/login
    - Login user
- POST /api/auth/logout
    - Logout user
- POST /api/auth/signup
    - Signup user

## Users

- GET /api/users/:id
    - Get user info

## Leagues

- GET /api/leagues 
    - Gets all of users leagues
- GET /api/leagues/:id
    - Gets data associated with league
- POST /api/leagues/add
    - Adds league to users' leagues
- DELETE /api/leagues/remove
    - Removes league from users' leagues

## Teams

- GET /api/teams 
    - Gets all of users teams
- GET /api/teams/:id
    - Gets data associated with team
- POST /api/teams/add
    - Adds team to users' teams
- DELETE /api/teams/remove
    - Removes team from users' teams


## Athletes

- GET /api/athletes 
    - Gets all of users athletes
- GET /api/athletes/:id
    -Gets data associated with athlete
- POST /api/athletes/add
    - Adds athlete to users' athletes
- DELETE /api/teams/remove
    - Removes athlete from users' athletes

## Articles

- GET /api/articles
    - Gets all articles
- GET /api/articles/:id
    - Gets single article
- POST /api/articles/add
    - Adds article to users' list
- DELETE /api/articles/remove
    - Removes article from users' list





