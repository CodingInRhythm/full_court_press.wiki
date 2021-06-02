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
- POST /api/leagues/
    - Adds league to users' leagues
- DELETE /api/leagues/:id
    - Removes league from users' leagues

## Teams

- GET /api/teams 
    - Gets all of users teams
- GET /api/teams/:id
    - Gets data associated with single team

## Player_Cards

- GET /api/user_player_cards
    - Gets all of leagues players
- GET /api/user_player_cards/:id
    -Gets data associated with athlete
- PUT /api/user_player_cards
    - Add/remove player from users collection

## Card_Comments

- GET /api/user_player_cards/:id/card_comments/
    - Gets all comments on single card
- GET /api/card_comments/:id
    - Gets single comment
- POST /api/card_comments
    - Post single comment
- PUT /api/card_comments/:id
    - Edit single comment
- DELETE /api/card_comments/:id
    - DELETE single comment






