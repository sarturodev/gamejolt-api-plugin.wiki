It is possible to handle several API requests at once and trigger an action after all requests have been successfully processed by the Game Jolt API or trigger an alternative action in case a request has been rejected or failed. 

## handle_requests(requests: Array, target: Node, resolve_action: String,  reject_action: String) -> void
Handle multiple Game Jolt API requests ([GameJoltAPIRequest](https://github.com/sarturodev/gamejolt-api-plugin/wiki/GameJoltAPIRequest) objects). 
* If all API requests are successfully processed by the Game Jolt Server, it will call the **resolve_action** function located in the **target** node.
* If one of the requests fails, it will call the **reject_action** function located in the **target** node. (optional)

### _Requests:_
Contains the requests ([GameJoltAPIRequest](https://github.com/sarturodev/gamejolt-api-plugin/wiki/GameJoltAPIRequest) objects) that will be handled by the `handle_requests` function.

### _Target:_
Node that contains the functions **resolve_action** and **reject_action**.

### _resolve_action(response:Array):_
Function to be called when all the Game Jolt API requests have been successfully processed. It will contain as parameter the responses given by the API Server, **each element of the array will contain the answer to the request made in the same order**.

### _Signal Output_:
* **api_request_completed(data: Array)** Returns an array which include the following Dictionary element:
  * **success: bool** It will return `true` if the response is received and processed successfully.
  * **[data]: Array** The name of [data] and its existence will depend on the GameJolt API response. Depending on the API response it may contain an empty array, or contain an array with more than one Dictionary element.
* **api_request_failed(error: String)** Returns an error message.

## Example