# Update Team
Update an existing team in an organization

## Methods
![](https://img.shields.io/badge/-PATCH-cyan)

## Request
```
PATCH http://localhost:3000/api/v1/organization/{orgname}/team/{teamname}
```

### Path Parameters
| Name | Description | Type | Required |
|------|-------------|------|----------|
| `orgname` | Organization name | `string` | Yes |
| `teamname` | Team name | `string` | Yes |

## Body
JSON body following the model [update team](./models-team-update_team)

```json
{
	"description": "Updated development team description",
	"role": "creator"
}
```

## Response
Return an `HTTP 200` with the updated [team](./models-team-team)

```json
{
	"name": "developers",
	"description": "Updated development team description",
	"role": "creator",
	"avatar": {
		"name": "developers",
		"hash": "a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6",
		"color": "#3498db",
		"kind": "team"
	},
	"can_view": true,
	"members_count": 5,
	"is_synced": false
}
```

## Errors
- [`400 - Bad Request`](./errors-errors_list#bad-request)
- [`401 - Unauthorized`](./errors-errors_list#unauthorized)
- [`403 - Forbidden`](./errors-errors_list#forbidden)
- [`404 - Not Found`](./errors-errors_list#not-found)
- [`500 - Internal Server Error`](./errors-errors_list#internal-server-error)
