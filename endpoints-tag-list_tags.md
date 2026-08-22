# List Tag
Get the list of tag in a repository

## Methods
![](https://img.shields.io/badge/-GET-blue)

## Request
```
GET http://localhost:3000/api/v1/repository/{reposiotry}/tag
```
- `repository` : Name of the repository with namespace (e.q. `{namespace}/{reponame}`)

## Query Params
| Name | Description | Type | Required |
|------|-------------|------|----------|
| `include_expired` | Include expired tags in results (default `false`) | `boolean` | No |
| `include_vulnerabilities` | Include vulnerabilities information (default `false` ) | `boolean` | No |

## Response
Return an `HTTP 200` with the list of [tag](models-tag-tag)
```json
[
  {
    "name": "latest",
    "reversion": false,
    "start_ts": "2026-06-27T14:39:05.357+02:00",
    "end_ts": null,
    "manifest_digest": "sha256:c766679d161d4ffe3dc4503b4c9f90b978f0d363fcedb02d1ae0cd271e645c0a",
    "is_manifest_list": false,
    "size": 2415,
    "last_modified": "2026-06-27T14:39:05.357+02:00"
  },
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
]
```

## Errors
- [`400 - Repository Invalid`](errors-errors_list#repository_invalid)
- [`401 - Unauthorized`](errors-errors_list#unauthorized)
- [`404 - Repository Namespace Not Found`](errors-errors_lis#repository_namespace_not_found)
- [`404 - Repository Not Found`](errors-errors_list#repository_not_found)
- [`500 - Internal Server Error`](errors-errors_list#internal-server-error)
