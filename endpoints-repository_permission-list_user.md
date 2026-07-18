# List User Repository Permissions
Get the list users permissions for a repository

## Methods
![](https://img.shields.io/badge/-GET-blue)

## Request
```
GET http://localhost:3000/api/v1/repository/{reposiotry}/permissions/user
```
- `repository` : Name of the repository with namespace (e.q. `{namespace}/{reponame}`)

## Params
No parameters available

## Response
Return an `HTTP 200` with the list of [user repository permissions](models-repository_permission-repository_permission)
```json
[
	{
		"name": "joe doe",
		"role": "admin",
		"avatar": {
			"color": "8bca4c",
			"hash": "sh256-6a71244bd3090669f47fc3bf20e18a180563e8adea9c1127ddeb969ba7fc10e0",
			"kind": "user",
			"name": "joe doe"
		},
	}
]
```

## Errors
- [`401 - Unauthorized`](errors-errors_list#unauthorized)
- [`500 - Internal Server Error`](errors-errors_list#internal-server-error)
