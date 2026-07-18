# Update User Repository Permission
Update a user repository permission

## Methods
![](https://img.shields.io/badge/-PATCH-cyan)

## Request
```
PATCH http://localhost:3000/api/v1/repository/{repository}/permissions/user/{username}
```
- `repository` : Name of the repository with namespace (e.q. `{namespace}/{reponame}`)
- `username` : Name of the user to update permission

## Body
JSON body following the model [update repository permission](models-repository_permission-update_repository_permission)

```json
{
	"role": "read"
}
```

## Response
Return an `HTTP 201` with the updated [repository permission](models-repository_permission-repository_permission)
```json
{
	"name": "joe doe",
	"role": "read",
	"avatar": {
		"color": "8bca4c",
		"hash": "sh256-6a71244bd3090669f47fc3bf20e18a180563e8adea9c1127ddeb969ba7fc10e0",
		"kind": "user",
		"name": "joe doe"
	},
}
```

## Errors
- [`400 - Repository Name Invalid`](errors-errors_list#repository-name-invalid)
- [`400 - Repository Namespace Invalid`](errors-errors_list#repository-namespace-invalid)
- [`404 - Repository Namespace Not Found`](errors-errors_list#repository-namespace-not-found)
- [`500 - Internal Server Error`](errors-errors_list#internal-server-error)