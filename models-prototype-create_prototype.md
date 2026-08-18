# Create Prototype Model
JSON object for create a prototype

## Fields
| Name | Description | Type |
|------|-------------|------|
| `role` | Name of the role to apply. Can be on of : `admin`, `read` or `write` | `string` |
| `activating_user_name` | Username | `string` |
| `delegate_name` | Username for delegate permission | `string` |
| `delagate_kind` | Kind type for delegate permission. Can be one of : `user` or `team` | `string` |

## Example
An exemple of `create prototype` object
```json	
{
    "role": "write",
    "activating_user_name": "tech-ben",
    "delegate_name": "amixem",
    "delegate_kind": "user"
}
```