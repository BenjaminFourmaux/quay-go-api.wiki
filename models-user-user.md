# User Model

JSON object for an User

## Fields
| Name | Description | Type |
|------|-------------|------|
| `anonymous` | If the user is anonymous  | `bool` |
| `avatar` | The avatar (picture) of the user | [`avatar`](./models-avatar) |
| `can_create_repo` | If the user can create an image repository | `bool` |
| `company` | Name of the user's company | `string (nullable)` |
| `email` | Email address of the user which using for login | `string` |
| `family_name` | Family name of the user | `string (nullable)` |
| `given_name` | Given name of the user | `string (nullable)` |
| `has_password_set` | If the user use a password for login | `bool` |
| `invoice_email` | If a invoice address is set | `bool` |
| `invoice_email_address` | The invoice address | `string (nullable)` |
| `is_free_account` | If the user is created from free (Open Source) instance of Quay | `bool` |
| `is_me` | If the user is the current user (identify by the provided API token) | `bool` |
| `location` | User's location (country, city ..) | `string (nullable)` |
| `logins` | Login methods | list of [`user login`](./models-user-user_login) |
| `organizations` | User's organizations | list of [`organization`](./models-organization) |
| `preferred_namespace` | If the user has a preferred namespace | `bool` |
| `prompts` | List of user's prompt | list of `string` |
| `super_user` | If the user is a super user | `bool` |
| `tag_expiration_s` | User set time before tag expiration in seconds | `integer` |
| `username` | Username of the user |  `string` |
| `verified` | If the user is verified | `bool` |

## Example
An exemple of `user` JSON model for an user
```json
{
	"anonymous": true,
	"avatar": {
		"color": "8bca4c",
		"hash": "sh256-6a71244bd3090669f47fc3bf20e18a180563e8adea9c1127ddeb969ba7fc10e0",
		"kind": "user",
		"name": "tech-ben"
	},
	"can_create_repo": true,
	"company": null,
	"email": "tech-ben@example.com",
	"family_name": null,
	"given_name": null,
	"has_password_set": true,
	"invoice_email": false,
	"invoice_eamil_address": null,
	"is_free_account": true,
	"is_me": true,
	"location": null,
	"logins": [
		{
			"metadata": "",
			"service": "",
			"service_identifier": ""
		}
	],
	"organizations": [
		{
			"avatar": {
				"color": "c4302b",
				"hash": "sha256-24e6654bfd1ab85bebb1f721a4be46e6fdb9ea8974d14442d3aaecd1f971fcbb",
				"kind": "org",
				"name": "youtube"
			},
			"can_cretate_repo": true,
			"is_org_admin": true,
			"name": "youtube",
			"preferred_namespace": null,
			"public": false,
		}
	],
	"preferred_namespace": null,
	"prompts": [],
	"super_user": true,
	"tag_expiration_s": 1209600,
	"username": "tech-ben",
	"verified": true,
}
```
