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
    - Gets all leagues
- GET /api/leagues/:id
    - Gets data associated with league
- POST /api/leagues/
    - Adds league to users' leagues
- DELETE /api/leagues/:id
    - Removes league from users' leagues

## Teams
<!--- Think about how to structure search query -->
- GET /api/teams 
    - Gets all of users teams
- GET /api/teams/:id
    - Gets data associated with single team
- POST /api/teams
    - User can create a team
- POST /api/teams:id
    - User can like/unlike a team
- PUT /api/teams/:id
    - User can edit team info
- DELETE /api/teams/:id
    - User can delete a team

## Player_Cards

- GET /api/player_cards/:leagueid
    - Gets all of leagues players
- GET /api/player_cards/:id
    -Get single instance of player card
- PUT /api/user_player_cards
    - Edit player card to add/drop from team or complete a trade

# Stretch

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






