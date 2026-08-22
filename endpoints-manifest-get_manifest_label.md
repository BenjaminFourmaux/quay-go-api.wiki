# Get a Manifest Label
Get a manifest label

## Methods
![](https://img.shields.io/badge/-GET-blue)

## Request
```
GET http://localhost:3000/api/v1/repository/{reposiotry}/manifest/{manifestRef}/labels/{labelId}
```
- `repository` : Name of the repository with namespace (e.q. `{namespace}/{reponame}`)
- `manifestRef` : SHA256 of a manifest
- `labelId` : Id (UUID) of a label

## Params
_No parameters_

## Response
Return an `HTTP 200` with the [manifest labels](models-manifest-manifest_label)
```json
{
	"id": "faf56a42-fb58-418a-bb0e-a21a34e32ef4",
	"key": "channel",
	"value": "jawed",
	"source_type": "api",
	"media_type": "text/plain"
}
```

## Errors
- [`400 - Repository Invalid`](errors-errors_list#repository_invalid)
- [`401 - Unauthorized`](errors-errors_list#unauthorized)
- [`404 - Manifest Label Not Found`](errors-errors_list#manifest_label_not_found)
- [`404 - Manifest Not Found`](errors-errors_list#manifest_not_found)
- [`404 - Repository Namespace Not Found`](errors-errors_list#repository_namespace_not_found)
- [`404 - Repository Not Found`](errors-errors_list#repository_not_found)
- [`500 - Internal Server Error`](errors-errors_list#internal-server-error)