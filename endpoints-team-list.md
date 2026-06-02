# List Teams
List all teams in an organization with optional filtering

## Methods
![](https://img.shields.io/badge/-GET-blue)

## Request
```
GET http://localhost:3000/api/v1/organization/{orgname}/team
```

### Path Parameters
| Name | Description | Type | Required |
|------|-------------|------|----------|
| `orgname` | Organization name | `string` | Yes |

### Query Parameters
| Name | Description | Type | Required |
|------|-------------|------|----------|
| `role` | Filter teams by role (`admin`, `creator`, `member`) | `string` | No |
| `name` | Filter teams by name (partial match) | `string` | No |

## Response
Return an `HTTP 200` with an array of [team](./models-team-team) objects

```json
[
	{
		"name": "owners",
		"description": "Organization owners",
		"role": "admin",
		"avatar": {
			"name": "owners",
			"hash": "ef2d127de37b942baad06145e54b0c619a1f22327b2ebbcfbec78f5564afe39d",
			"color": "#f7b6d2",
			"kind": "team"
		},
		"can_view": true,
		"members_count": 3,
		"is_synced": false
	},
	{
		"name": "developers",
		"description": "Development team",
		"role": "member",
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
]
```

## Errors
- [`401 - Unauthorized`](./errors-errors_list#unauthorized)
- [`403 - Forbidden`](./errors-errors_list#forbidden)
- [`404 - Not Found`](./errors-errors_list#not-found)
- [`500 - Internal Server Error`](./errors-errors_list#internal-server-error)
