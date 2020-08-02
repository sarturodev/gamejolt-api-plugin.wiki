The following functions allow you to implement the [**Score**](https://gamejolt.com/game-api/doc/scores) feature in your games.
# Functions

## add_score(params: Dictionary, options: Dictionary) -> [GameJoltAPIRequest](https://github.com/sarturodev/gamejolt-api-plugin/wiki/GameJoltAPIRequest)
Adds a score for a user or guest. 

To add the score to a Game Jolt user, it is necessary to enter the parameters: "username" and "user_token". 

### _Parameters:_
* **'username': String (optional)** The player's username.
* **'user_token': String (optional)**  The player's game_token.
* **'guest': String (optional)**  The guest's name.
* **'score': String** This is a string value associated with the score.
* **'sort': int** This is a numerical sorting value associated with the score. You can introduce the same score value.
* **'extra_data': String (optional)** Store extra data as a string.
* **'table_id': String** Store extra data as a string.

### _Options:_
* **'ssl': bool (optional)** If SSL is enabled (set to `true`), API requests are made by using the HTTPS protocol. (Enabled by default).

### _Signal Output_:
*  **api_request_completed(data: Array)** Returns an empty array.
*  **api_request_failed(error: String)** Returns an error message.

## get_rank(params: Dictionary, options: Dictionary) -> [GameJoltAPIRequest](https://github.com/sarturodev/gamejolt-api-plugin/wiki/GameJoltAPIRequest)
Returns the rank (position) of a particular score on a Score Table (table ID).

### _Parameters:_
* **'sort': int** This is a numerical sorting value that is represented by rank on the score table.
* **'table_id': String** Store extra data as a string.

### _Options:_
* **'ssl': bool (optional)** If SSL is enabled (set to `true`), API requests are made by using the HTTPS protocol. (Enabled by default).

### _Signal Output_:
* **api_request_completed(data: Array)** Returns an array element with the following Dictionary:
  * **"rank": int** The rank of the score in the Score Table (Table ID).
* **api_request_failed(error: String)** Returns an error message.

## fetch_score(params: Dictionary, options: Dictionary) -> [GameJoltAPIRequest](https://github.com/sarturodev/gamejolt-api-plugin/wiki/GameJoltAPIRequest)
Returns a list of scores either for a user or globally for a game.

To retrieve the score of a Game Jolt user, it is necessary to enter the parameters: "username" and "user_token". 

### _Parameters:_
* **'limit': int (optional)** The number of scores you'd like to return.
* **'table_id': String (optional)** The ID of the score table.
* **'username': String (optional)** The player's username.
* **'user_token': String (optional)**  The player's game_token.
* **'guest': String (optional)**  The guest's name.
* **'better_than': String (optional)**  Fetch only scores better than this score sort value.
* **'worse_than': String (optional)**  Fetch only scores worse than this score sort value.

### _Options:_
* **'ssl': bool (optional)** If SSL is enabled (set to `true`), API requests are made by using the HTTPS protocol. (Enabled by default).

### _Signal Output_:
* **api_request_completed(data: Array)** Returns an array of several elements, each one with the following Dictionary:
  * **"score": String** The Score (in String value).
  * **"sort": int** The score's numerical sort value.
  * **"extra_data": String** Any extra data associated with the score.
  * **"user": String** If this is a user score, this is the display name for the user.
  * **"guest": String** If this is a guest score, this is the guest's submitted name.
  * **"stored": String** Returns when the score was logged by the user. Example: '1 week ago'
  * **"stored_timestamp": int** Returns the timestamp (in seconds) of when the score was logged by the user. Example: 1502471604
* **api_request_failed(error: String)** Returns an error message.

## tables(options: Dictionary) -> [GameJoltAPIRequest](https://github.com/sarturodev/gamejolt-api-plugin/wiki/GameJoltAPIRequest)
Returns a list of score tables for a game.

### _Options:_
* **'ssl': bool (optional)** If SSL is enabled (set to `true`), API requests are made by using the HTTPS protocol. (Enabled by default).

### _Signal Output_:
* **api_request_completed(data: Array)** Returns an array of several elements, each one with the following Dictionary:
  * **"id": int** The ID of the score table.
  * **"name": string** The developer-defined name of the score table.
  * **"description": String** The developer-defined description of the score table.
  * **"primary": int** Whether or not this is the default score table. Primary table = 1. Other tables = 0. **Scores are submitted to the primary table by default.**
* **api_request_failed(error: String)** Returns an error message.


