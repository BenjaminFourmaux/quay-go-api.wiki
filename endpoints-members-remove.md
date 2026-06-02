# Remove Team Member
Remove a member from a team in an organization

## Methods
![](https://img.shields.io/badge/-DELETE-red)

## Request
```
DELETE http://localhost:3000/api/v1/organization/{orgname}/team/{teamname}/members/{membername}
```

### Path Parameters
| Name | Description | Type | Required |
|------|-------------|------|----------|
| `orgname` | Organization name | `string` | Yes |
| `teamname` | Team name | `string` | Yes |
| `membername` | Username or robot account name to remove | `string` | Yes |

## Response
Return an `HTTP 204 No Content` with empty body

## Errors
- [`401 - Unauthorized`](./errors-errors_list#unauthorized)
- [`403 - Forbidden`](./errors-errors_list#forbidden)
- [`404 - Not Found`](./errors-errors_list#not-found)
- [`500 - Internal Server Error`](./errors-errors_list#internal-server-error)
