# List Messages
Get the list of actual messages displayed

## Methods
![](https://img.shields.io/badge/-GET-blue)

## Request
```
GET http://localhost:3000/api/v1/messages
```

## Params
Available URL parameters

| name | description | value |
| ---- | ----------- | ----- |
| `severity` | (Optional) Filter on severity | `info`, `warning` or `error` | 

## Response
Return an `HTTP 200` with the list of [messages](./models-message-message)
```json
[
	{
		"content": "This is **dev** env",
		"media_type": "text/markdown",
		"severity": "info",
		"uuid": "f7d7397a-5558-4f90-a66a-32c8ae536126"
	}
]
```

## Errors
- [`401 - Unauthorized`](./errors-errors_list#unauthorized)
- [`500 - Internal Server Error`](./errors-errors_list#internal-server-error)
