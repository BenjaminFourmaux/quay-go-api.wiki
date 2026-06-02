# Create Team Model
JSON object for creating a new Team within an Organization

## Fields
| Name | Description | Type |
|------|-------------|------|
| `name` | Team name (alphanumeric in lower case) - Optional | `string` |
| `description` | Team's description - Optional | `string` |
| `role` | Role of the team in the organization (Can be one of: `admin`, `creator` or `member`) - Optional | `string` |

## Example
An example of `create team` request body
```json
{
	"name": "developers",
	"description": "Development team members",
	"role": "member"
}
```

Minimal example (all fields optional):
```json
{
	"name": "developers"
}
```
