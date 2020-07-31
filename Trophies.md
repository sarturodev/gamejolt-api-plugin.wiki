The following functions allow you to implement the [*Trophy*](https://gamejolt.com/game-api/doc/trophies) feature in your games.

# Functions

## fetch_trophy(params: Dictionary, options: Dictionary) -> [GameJoltAPIRequest](https://github.com/sarturodev/gamejolt-api-plugin/wiki/GameJoltAPIRequest)
Returns one trophy or multiple trophies, depending on the parameters passed in.

To retrieve the trophies of a Game Jolt user, it is necessary to enter the parameters: "username" and "user_token". 

### _Parameters:_
* **'username': String** (optional) The player's username.
* **'user_token': String** (optional)  The player's game_token.
* **'achieved': bool** (opcional) Set `true` to return only the achieved trophies for a user.  Set `false` to return only trophies the user hasn't achieved. If you dont introduce this parameter, it will retrieve all trophies. 
* **'sort': int** This is a numerical sorting value associated with the score. You can introduce the same score value.
* **'extra_data': String** (optional) Store extra data as a string.
* **'table_id': String** Store extra data as a string.