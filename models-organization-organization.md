# Organization Model
JSON object for an Organization
An Organization can be considered like a repository namespace or like a project namespace.

## Fields
| Name | Description | Type |
|------|-------------|------|
| `name` | Organization name | `string` |
| `avatar` | Avatar (profil pic) of the Organization | [`Avatar`](models-avatar) |
| `is_admin` | If the user is admin of this organization | `bool` |
| `is_member` | If the user is a member of this organization | `bool` |
| `teams` | List of the organization's team | List of [Team](models-team-team) |
| `invoice_email` | If this organization has an invoice email | `bool` |
| `invoice_email_address` | The invoice email address if the organization has invoice email | `string (nullable)` | 
| `tag_expiration_s` | Tag expiration in seconds (Default:  `1209600`) | `number` |
| `is_free_account` | If the organization is created in free instance of Quay | `bool` |

## Example
An exemple of `organization` object
```json
{
	"name": "youtube",
	"avatar": {
		"color": "c4302b",
		"hash": "sha256-24e6654bfd1ab85bebb1f721a4be46e6fdb9ea8974d14442d3aaecd1f971fcbb",
		"kind": "org",
		"name": "youtube"
	},
	"is_admin": true,
	"is_member": false,
	"teams": [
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
	],
	"invoice_email": false,
	"invoice_email_address": null,
	"tag_expiration_s":  1209600,
	"is_free_account": true
}
```
