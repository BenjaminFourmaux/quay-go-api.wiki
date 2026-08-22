# Update Tag
Update a tag

## Methods
![](https://img.shields.io/badge/-PUT-yellow)

## Request
```
PUT http://localhost:3000/api/v1/repository/{reposiotry}/tag/{tag}
```
- `repository` : Name of the repository with namespace (e.q. `{namespace}/{reponame}`)
- `tag` : Name of the tag

## Params
_No parameters_

## Body
Send a [Update Tag](models-tag-update_tag) JSON object
```json
{
	"immutable": false,
	"expiration": 1450000,
	"manifest_digest": "sha256:a625679d161d4ffe3dc4514c4c9f90b978f0d363fcedb02d1ae0cb761e646b1b"
}
```

## Response
Return an `HTTP 200` with the updated [tag](models-tag-tag)
```json
{
	"name": "1.0",
	"reversion": false,
	"start_ts": "2026-07-26T00:33:00.11+02:00",
	"end_ts": null,
	"manifest_digest": "sha256:c766679d161d4ffe3dc4503b4c9f90b978f0d363fcedb02d1ae0cd271e645c0a",
	"is_manifest_list": false,
	"size": 2415,
	"last_modified": "2026-07-26T00:33:00.11+02:00"
}
```

## Errors
- [`400 - Invalid Expiration Date`](errors-errors_list#tag_expiration_invalid)
- [`400 - Repository Invalid`](errors-errors_list#repository_invalid)
- [`400 - Tag Name Invalid`](errors-errors_list#tag_name_invalid)
- [`401 - Unauthorized`](errors-errors_list#unauthorized)
- [`404 - Manifest Not Found`](errors-errors_list#manifest_not_found)
- [`404 - Repository Namespace Not Found`](errors-errors_lis#repository_namespace_not_found)
- [`404 - Repository Not Found`](errors-errors_list#repository_not_found)
- [`404 - Tag Not Found`](errors-errors_list#tag_not_found)
- [`500 - Internal Server Error`](errors-errors_list#internal-server-error)
