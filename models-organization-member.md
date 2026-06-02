# Organization Member Model
JSON object representing a member of an Organization

An organization member can be either a regular user or a robot account. Each member may be part of multiple teams within the organization and have access to multiple repositories.

## Fields
| Name | Description | Type |
|------|-------------|------|
| `name` | Username or robot account name | `string` |
| `kind` | Type of member (Can be one of: `user` or `robot`) | `string` |
| `avatar` | Avatar (profile pic) of the member | [`Avatar`](./models-avatar) |
| `teams` | List of teams this member belongs to in the organization | `array[string]` |
| `repositories` | List of repositories this member has access to in the organization | `array[string]` |

## Example
An example of `organization member` object
```json
{
	"name": "alice_smith",
	"kind": "user",
	"avatar": {
		"name": "alice_smith",
		"hash": "f7b6d2e3c4a5b6c7d8e9f0a1b2c3d4e5",
		"color": "#2ecc71",
		"kind": "user"
	},
	"teams": [
		"owners",
		"developers"
	],
	"repositories": [
		"api",
		"web-app",
		"docs"
	]
}
```

Example with robot account:
```json
{
	"name": "deploy_bot",
	"kind": "robot",
	"avatar": {
		"name": "deploy_bot",
		"hash": "9c8b7a6f5e4d3c2b1a0f9e8d7c6b5a49",
		"color": "#f39c12",
		"kind": "robot"
	},
	"teams": [
		"deployers"
	],
	"repositories": [
		"api",
		"infrastructure"
	]
}
```
