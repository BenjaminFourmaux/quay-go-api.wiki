# Add Team Member
Add a member to a team in an organization

## Methods
![](https://img.shields.io/badge/-PUT-yellow)

## Request
```
PUT http://localhost:3000/api/v1/organization/{orgname}/team/{teamname}/members/{membername}
```

### Path Parameters
| Name | Description | Type | Required |
|------|-------------|------|----------|
| `orgname` | Organization name | `string` | Yes |
| `teamname` | Team name | `string` | Yes |
| `membername` | Username or robot account name to add | `string` | Yes |

## Body
No request body required. The member is identified by the URL path parameter.

## Response
Return an `HTTP 200` with the added [team member](./models-team-member) object

```json
{
	"name": "new_developer",
	"kind": "user",
	"is_robot": false,
	"avatar": {
		"name": "new_developer",
		"hash": "f1e2d3c4b5a6f7e8d9c0b1a2f3e4d5c6",
		"color": "#9b59b6",
		"kind": "user"
	},
	"invited": false
}
```

## Errors
- [`400 - Bad Request`](./errors-errors_list#bad-request)
- [`401 - Unauthorized`](./errors-errors_list#unauthorized)
- [`403 - Forbidden`](./errors-errors_list#forbidden)
- [`404 - Not Found`](./errors-errors_list#not-found)
- [`409 - Conflict`](./errors-errors_list#conflict)
- [`500 - Internal Server Error`](./errors-errors_list#internal-server-error)
