# Update Team Model
JSON object for updating an existing Team

## Fields
| Name | Description | Type |
|------|-------------|------|
| `description` | Team's description - Optional | `string` |
| `role` | Role of the team in the organization (Can be one of: `admin`, `creator` or `member`) - Optional | `string` |

## Example
An example of `update team` request body
```json
{
	"description": "Updated development team description",
	"role": "creator"
}
```

Minimal example (updating only description):
```json
{
	"description": "New description"
}
```
