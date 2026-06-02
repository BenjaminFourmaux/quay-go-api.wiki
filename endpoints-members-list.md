# List Team Members
List all members of a team in an organization with optional filtering

## Methods
![](https://img.shields.io/badge/-GET-blue)

## Request
```
GET http://localhost:3000/api/v1/organization/{orgname}/team/{teamname}/members
```

### Path Parameters
| Name | Description | Type | Required |
|------|-------------|------|----------|
| `orgname` | Organization name | `string` | Yes |
| `teamname` | Team name | `string` | Yes |

### Query Parameters
| Name | Description | Type | Required |
|------|-------------|------|----------|
| `is_robot` | Filter to show only robot accounts (true/false) | `boolean` | No |
| `is_invited` | Filter to show only invited members (true/false) | `boolean` | No |

## Response
Return an `HTTP 200` with an array of [team member](./models-team-member) objects

```json
[
	{
		"name": "john_doe",
		"kind": "user",
		"is_robot": false,
		"avatar": {
			"name": "john_doe",
			"hash": "d41d8cd98f00b204e9800998ecf8427e",
			"color": "#3498db",
			"kind": "user"
		},
		"invited": false
	},
	{
		"name": "jane_smith",
		"kind": "user",
		"is_robot": false,
		"avatar": {
			"name": "jane_smith",
			"hash": "e2f1e9d8c7b6a5f4e3d2c1b0a9f8e7d6",
			"color": "#2ecc71",
			"kind": "user"
		},
		"invited": false
	},
	{
		"name": "ci_robot",
		"kind": "robot",
		"is_robot": true,
		"avatar": {
			"name": "ci_robot",
			"hash": "a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6",
			"color": "#e74c3c",
			"kind": "robot"
		},
		"invited": false
	}
]
```

## Errors
- [`401 - Unauthorized`](./errors-errors_list#unauthorized)
- [`403 - Forbidden`](./errors-errors_list#forbidden)
- [`404 - Not Found`](./errors-errors_list#not-found)
- [`500 - Internal Server Error`](./errors-errors_list#internal-server-error)
