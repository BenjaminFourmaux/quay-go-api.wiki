# Delete Organization
Delete an Organization and also delete associate Teams and members

## Methods
![](https://img.shields.io/badge/-DELETE-red)

## Request
```
DELETE http://localhost:3000/api/v1/organization/{orgname}
```
- `orgname` : Name of the organization

## Response
Return an `HTTP 204` no content  

## Errors
- [`401 - Unauthorized`](errors-errors_list#unauthorized)
- [`500 - Internal Server Error`](errors-errors_list#internal-server-error)
