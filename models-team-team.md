# Team Model
JSON object for a Team
A team is a group of user with a role (permissions) on a [Organization](models-organization-organization).
A team depending of one organization and is unique.

## Fields
| Name | Description | Type |
|------|-------------|------|
| `name` | Team name (alphanumeric in lower case) | `string` |
| `description` | Team's description | `string` |
| `role` | Role of the team in the associate Organization (Can be one of: `admin`, `creator` or `member`) | `string` |
| `avatar` | Avatar (profil pic) of the Organization | [`Avatar`](models-avatar) |
| `can_view` | If the current user (identified via the OAuth token) can view this team | `bool` |
| `members_count` | Number of team members | `int` |
| `is_synced` | If the team is synced with a OAuth group | `bool` |

## Example
An exemple of `team` object
```json
{
	"name": "onwers",
	"description": "",
	"role": "admin",
	"avatar": {
		"name": "owners",
		"hash": "ef2d127de37b942baad06145e54b0c619a1f22327b2ebbcfbec78f5564afe39d",
		"color": "#f7b6d2",
		"kind": "team"
	},
	"can_view": true,
	"members_count": 1,
	"is_synced": false
}
```
