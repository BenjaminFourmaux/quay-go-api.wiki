# Create Message
Create a new message to display on WebUI

## Methods
![](https://img.shields.io/badge/-POST-green)

## Request
```
POST http://localhost:3000/api/v1/messages
```

## Body
JSON body following the model [create message](./models-message-create_message)

```json
{
	"content": "Maintenance scheduled for _August 23_",
	"severity": "warning",
}
```

## Response
Return an `HTTP 201` with the created [message](./models-message-message)
```json
{
	"content": "Maintenance scheduled for _August 23_",
	"media_type": "text/markdown",
	"severity": "warning",
	"uuid": "49c19419-080a-48fc-b278-cc20bed96cd2"
}
```

## Errors
- [`400 - message_invalid_severity`](errors-errors_list#message_invalid_severity)
- [`401 - Unauthorized`](./errors-errors_list#unauthorized)
- [`500 - Internal Server Error`](./errors-errors_list#internal-server-error)
