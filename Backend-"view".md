1. Table 1
- Model: User/player
- router

2. Table 2
-  Model: Lobby 
-  router

3. Table 3
- Model: Board 
- router


Endpoints:
post /home - Signup
post /login - Login
put /start-game - Lobby

Implement stream (or socket.io) on every endpoint (?)

- Count wins/loss for each player: https://github.com/hgmallar/TicTacToe/blob/master/models/users.js
- Updates a users score: https://github.com/hgmallar/TicTacToe/blob/master/routes/apiRoutes.js