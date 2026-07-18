# Repository Permission Model
JSON object for a repository permission

## Fields
| Name | Description | Type |
|------|-------------|------|
| `name` | Name of the User/Team covered by this permission | `string` |
| `role` | Name of the permission role. Can be on of `admin`, `write` or `read` | `string` |
| `avatar` | User or Team avatar (profil pic) | [`Avatar`](models-avatar) |
| `is_robot` | Only for User permission. If the user is a robot account | `bool` |

## Example
An exemple of `repository permission` object for an user permission
```json
{
	"name": "joe doe",
	"role": "admin",
	"avatar": {
		"color": "8bca4c",
		"hash": "sh256-6a71244bd3090669f47fc3bf20e18a180563e8adea9c1127ddeb969ba7fc10e0",
		"kind": "user",
		"name": "joe doe"
	},
	"is_robot": false
}
```
