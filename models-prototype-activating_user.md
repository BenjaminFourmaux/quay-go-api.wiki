# Activating user Model
JSON object for a prototype activating user

## Fields
| Name | Description | Type |
|------|-------------|------|
| `name` | Name of the user/robot/team to use his permissions | `string` |
| `is_robot` | Is a robot account | `bool` |
| `kind` | Type of activating. Can one of : `user`, `robot` or `team` | `string` |
| `is_org_menber` | If the kind is member of the organization | `bool` |
| `avatar` | Avatar of the kind | [Avatar](models-avatar) |

## Example
An exemple of `activating user` object
```json	
{
  "name": "tech-ben",
  "is_robot": false,
  "kind": "user",
  "is_org_member": true,
  "avatar": {
	"name": "tech-ben",
	"hash": "3a2d9104de02421d5f5fd1c67b2da4046e711f973970f9b18fcc72ecfd5d1651",
	"color": "#f7b6d2",
	"kind": "user"
  }
}
```