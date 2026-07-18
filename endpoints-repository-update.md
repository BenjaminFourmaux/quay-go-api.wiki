# Update Repository
Update a repository


## Methods
![](https://img.shields.io/badge/-PATCH-cyan)

## Request
```
PATCH http://localhost:3000/api/v1/repository/{repository}
```
- `repository` : Name of the repository with namespace (e.q. `{namespace}/{reponame}`)

## Body
JSON body following the model [update repository](models-repository-update_repository)

```json
{
	"descrption": "This the new description"
}
```

## Response
Return an `HTTP 201` with the updated [repository](models-repository-repository)
```json
{
	"name": "shorts",
	"namespace": "youtube",
	"descrption": "This the new description",
	"kind": "image",
	"state": "NORMAL",
	"is_public": true,
	"is_starred": false,
}
```

## Errors
- [`400 - Repository Name Invalid`](errors-errors_list#repository-name-invalid)
- [`400 - Repository Namespace Invalid`](errors-errors_list#repository-namespace-invalid)
- [`400 - Repository Kind Invalid`](errors-errors_list#repository-kind-invalid)
- [`400 - Repository Already Exists`](errors-errors_list#repository-already-exists)
- [`401 - Unauthorized`](errors-errors_list#unauthorized)
- [`404 - Repository Namespace Not Found`](errors-errors_list#repository-namespace-not-found)
- [`500 - Internal Server Error`](errors-errors_list#internal-server-error)
