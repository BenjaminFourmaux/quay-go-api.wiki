# Get current user
Get the list of actual messages displayed

## Methods
![](https://img.shields.io/badge/-GET-blue)

## Request
```
GET http://localhost:3000/api/v1/users/me
```

## Response
Return an `HTTP 200` with current [user](./models-user-user) information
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

## Errors
- [`401 - Unauthorized`](./errors-errors_list#unauthorized)
- [`500 - Internal Server Error`](./errors-errors_list#internal-server-error)
