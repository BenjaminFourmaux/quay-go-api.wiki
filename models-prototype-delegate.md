# Delegate Model
JSON object for a prototype delegate

## Fields
| Name | Description | Type |
|------|-------------|------|
| `name` | Name of the user/robot/team to use his permissions | `string` |
| `is_robot` | Is a robot account | `bool` |
| `kind` | Type of activating. Can one of : `user`, `robot` or `team` | `string` |
| `is_org_menber` | If the kind is member of the organization | `bool` |
| `avatar` | Avatar of the kind | [Avatar](models-avatar) |

## Example
An exemple of `delegate` object
```json	
{
  "name": "amixem",
  "is_robot": false,
  "kind": "user",
  "is_org_member": false,
  "avatar": {
	"name": "amixem",
	"hash": "cc0b683e35534b765066a4667becbbed7008350166f9251d9cd1d518b9059f7b",
	"color": "#c49c94",
	"kind": "user"
  }
}
```