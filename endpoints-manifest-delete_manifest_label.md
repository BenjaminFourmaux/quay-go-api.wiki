# Remove a Manifest Label
Remove a manifest label

## Methods
![](https://img.shields.io/badge/-DELETE-red)

## Request
```
DELETE http://localhost:3000/api/v1/repository/{reposiotry}/manifest/{manifestRef}/labels/{labelId}
```
- `repository` : Name of the repository with namespace (e.q. `{namespace}/{reponame}`)
- `manifestRef` : SHA256 of a manifest
- `labelId` : Id (UUID) of a label

## Params
_No parameters_

## Response
Return an `HTTP 204 - No Content` in case of successful

## Errors
- [`401 - Unauthorized`](errors-errors_list#unauthorized)
- [`500 - Internal Server Error`](errors-errors_list#internal-server-error)