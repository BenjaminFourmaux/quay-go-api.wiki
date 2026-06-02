# Create Team
Create a new team in an organization

## Methods
![](https://img.shields.io/badge/-POST-green)

## Request
```
POST http://localhost:3000/api/v1/organization/{orgname}/team
```

### Path Parameters
| Name | Description | Type | Required |
|------|-------------|------|----------|
| `orgname` | Organization name | `string` | Yes |

## Body
JSON body following the model [create team](./models-team-create_team)

```json
{
	"name": "developers",
	"description": "Development team members",
	"role": "member"
}
```

## Response
Return an `HTTP 201` with the created [team](./models-team-team)

```json
{
	"name": "developers",
	"description": "Development team members",
	"role": "member",
	"avatar": {
		"name": "developers",
		"hash": "a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6",
		"color": "#3498db",
		"kind": "team"
	},
	"can_view": true,
	"members_count": 0,
	"is_synced": false
}
```

## Errors
- [`400 - Bad Request`](./errors-errors_list#bad-request)
- [`401 - Unauthorized`](./errors-errors_list#unauthorized)
- [`403 - Forbidden`](./errors-errors_list#forbidden)
- [`500 - Internal Server Error`](./errors-errors_list#internal-server-error)
