The following functions allow you to implement the [**Score**](https://gamejolt.com/game-api/doc/scores) feature in your games.
# Functions

## add_score(params: Dictionary, options: Dictionary) -> GameJoltAPIRequest
Adds a score for a user or guest. 

To add the score to a Game Jolt user, it is necessary to enter the parameters: "username" and "game_token". 

### _Parameters:_
* **'username': String** (optional) The player's username.
* **'user_token': String** (optional)  The player's game_token.
* **'guest': String** (optional)  The guest's name.
* **'score': int** The guest's name.
* **'sort': int** This is a numerical sorting value associated with the score. You can introduce the same score value.
* **'extra_data': String** (optional) Store extra data as a string.
* **'table_id': String** Store extra data as a string.

### _Signal data_:
*  **_on_api_request(data: Array)**: Returns an empty array.
*  **_on_api_failed(error: String)**: Returns an error message.


