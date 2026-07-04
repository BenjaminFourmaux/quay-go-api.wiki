# Update Organization
Update organization details

## Methods
![](https://img.shields.io/badge/-PATCH-cyan)

## Request
```
PATCH http://localhost:3000/api/v1/organization/{orgname}
```
- `orgname` : Name of the organization

## Body
JSON body following the model [update organization](models-organization-update_organization)

```json
{
	"email": "string",
	"invoice_email": true,
	"invoice_email_address": "string",
	"tag_expiration_s": 5000
}
```

## Response
Return an `HTTP 200` with the created [organization](models-organization-organization)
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
	"tag_expiration_s":  5000,
	"is_free_account": true
}
```

## Errors
- [`401 - Unauthorized`](errors-errors_list#unauthorized)
- [`500 - Internal Server Error`](errors-errors_list#internal-server-error)
