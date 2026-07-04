# Update Message
Update a message

## Methods
![](https://img.shields.io/badge/-PATCH-cyan)

## Request
```
PATCH http://localhost:3000/api/v1/messages/{uuid}
```
- `uuid` : UUID of the message to update

## Body
JSON body following the model [update message](models-message-update_message)

```json
{
	"content": "Maintenance scheduled for June 23_",
	"severity": "error",
}
```

## Response
Return an `HTTP 200` with the created [message](models-message-message)
```json
{
	"content": "Maintenance scheduled for _June 23_",
	"media_type": "text/markdown",
	"severity": "error",
	"uuid": "49c19419-080a-48fc-b278-cc20bed96cd2"
}
```

## Errors
- [`400 - message_invalid_severity`](errors-errors_list#message_invalid_severity)
- [`401 - Unauthorized`](errors-errors_list#unauthorized)
- [`500 - Internal Server Error`](errors-errors_list#internal-server-error)
