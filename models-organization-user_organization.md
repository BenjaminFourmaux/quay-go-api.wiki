# User Organization Model
JSON object for an User Organization
An Organization can be considered like a repository namespace or like a project namespace.

## Fields
| Name | Description | Type |
|------|-------------|------|
| `name` | Organization name | `string` |
| `avatar` | Avatar (profil pic) of the Organization | [`Avatar`](./models-avatar) |
| `can_create_repo` | If the user (identified by the API token) can create repository on this Organization | `bool` |
| `public` | If the Organization is public (accessible from non logged user) | `bool` |
| `is_org_admin` | If the user (identified by the APU token) is the admin of this Organization | `bool` |
| `preferred_namespace` | If the Organization have a preferred namespace | `bool` |

## Example
An exemple of `user organization` object
```json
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
```
