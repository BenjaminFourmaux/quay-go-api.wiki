# Delete Message
Delete a message

## Methods
![](https://img.shields.io/badge/-DELETE-red)

## Request
```
DELETE http://localhost:3000/api/v1/messages/{uuid}
```
- `uuid` : UUID of the message to delete

## Response
Return an `HTTP 204` no content  

## Errors
- [`401 - Unauthorized`](./errors-errors_list#unauthorized)
- [`500 - Internal Server Error`](./errors-errors_list#internal-server-error)
