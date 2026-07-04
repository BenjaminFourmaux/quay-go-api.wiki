# List Organizations
Get the list of organizations (accessible by the user)

## Methods
![](https://img.shields.io/badge/-GET-blue)

## Request
```
GET http://localhost:3000/api/v1/organization
```

## Params
Available URL parameters

| name | description | value |
| ---- | ----------- | ----- |
| `is_public` | (Optional) Filter result on type of organization | `true` or `false` | 

## Response
Return an `HTTP 200` with the list of [user organization](models-organization-user_organization)
```json
[
	{
		"name": "youtube",
		"avatar": {
			"color": "c4302b",
			"hash": "sha256-24e6654bfd1ab85bebb1f721a4be46e6fdb9ea8974d14442d3aaecd1f971fcbb",
			"kind": "org",
			"name": "youtube"
		},
		"can_cretate_repo": true,
		"is_org_admin": true,
		"preferred_namespace": null,
		"public": false,
	}
]
```

## Errors
- [`401 - Unauthorized`](errors-errors_list#unauthorized)
- [`500 - Internal Server Error`](errors-errors_list#internal-server-error)
