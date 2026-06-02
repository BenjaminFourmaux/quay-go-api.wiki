# Team Member Model
JSON object representing a member of a Team

A team member can be either a regular user or a robot account, and may be invited but not yet accepted the invitation.

## Fields
| Name | Description | Type |
|------|-------------|------|
| `name` | Username or robot account name | `string` |
| `kind` | Type of member (Can be one of: `user` or `robot`) | `string` |
| `is_robot` | Whether this member is a robot account | `bool` |
| `avatar` | Avatar (profile pic) of the member | [`Avatar`](./models-avatar) |
| `invited` | Whether the member has been invited but not yet accepted | `bool` |

## Example
An example of `team member` object
```json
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
}
```

Example with robot account:
```json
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
```
