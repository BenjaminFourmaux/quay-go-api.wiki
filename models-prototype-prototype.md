# Prototype Model
JSON object for a prototype

A prototype allow to apply specific role on repository for specific users, robots or teams


## Fields
| Name | Description | Type |
|------|-------------|------|
| `id` | UUID of the prototype | `string` |
| `role` | Name of the role to apply. Can be on of : `admin`, `read` or `write` | `string` |
| `activating_user` | Describe the type of the ressource which apply this role | [ActivatingUser](models-prototype-activating_user) |
| `delegate` | Describe the type to pick up permissions | [Delegate](models-prototype-delegate) |

## Example
An exemple of `prototype` object
```json	
{
    "id": "87759319-afab-46ce-8f9b-9af5e2c2077c",
    "role": "read",
    "activating_user": {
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
    },
    "delegate": {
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
  }
```