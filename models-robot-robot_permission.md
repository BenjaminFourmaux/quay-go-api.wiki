# Robot Permission Model
JSON object for a robot permission

## Fields
| Name | Description | Type |
|------|-------------|------|
| `repository` | Repository where the permission apply | [RobotPermissionRepository](models-robot-robot_permission_repository) |
| `role` | Role of the robot on the repository. Can be one of : `admin`, `write` or `read` | `string` |

## Example
An exemple of `robot permission` object
```json	
{
	"repository": {
		"name": "youtube",
		"is_public": true
	},
	"role": "read"
}
```