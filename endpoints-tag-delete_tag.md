# Delete Tag
Delete a tag

## Methods
![](https://img.shields.io/badge/-DELETE-red)

## Request
```
DELETE http://localhost:3000/api/v1/repository/{reposiotry}/tag/{tag}
```
- `repository` : Name of the repository with namespace (e.q. `{namespace}/{reponame}`)
- `tag` : Name of the tag

## Params
_No parameters_

## Response
Return an `HTTP 204 No Content` in case of successful 

## Errors
- [`400 - Repository Invalid`](errors-errors_list#repository_invalid)
- [`400 - Tag Name Invalid`](errors-errors_list#tag_name_invalid)
- [`401 - Unauthorized`](errors-errors_list#unauthorized)
- [`404 - Repository Namespace Not Found`](errors-errors_lis#repository_namespace_not_found)
- [`404 - Repository Not Found`](errors-errors_list#repository_not_found)
- [`404 - Tag Not Found`](errors-errors_list#tag_not_found)
- [`500 - Internal Server Error`](errors-errors_list#internal-server-error))
