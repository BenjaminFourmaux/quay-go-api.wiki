# Add a manifest label
Add a label to a manifest

## Methods
![](https://img.shields.io/badge/-POST-green)

## Request
```
POST http://localhost:3000/api/v1/repository/{reposiotry}/manifest/{manifestRef}/labels
```
- `repository` : Name of the repository with namespace (e.q. `{namespace}/{reponame}`)
- `manifestRef` : SHA256 of a manifest

## Params
_No parameters_

## Body
Send a [Add Label](models-manifest-add_manifest_label) JSON object
```json
{
    "key": "channel",
    "value": "jawed",
}
```

## Response
Return an `HTTP 201 - Created` with the created [manifest label](models-manifest-manifest_label)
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
- [`404 - Manifest Not Found`](errors-errors_list#manifest_not_found)
- [`404 - Repository Namespace Not Found`](errors-errors_list#repository_namespace_not_found)
- [`404 - Repository Not Found`](errors-errors_list#repository_not_found)
- [`500 - Internal Server Error`](errors-errors_list#internal-server-error)