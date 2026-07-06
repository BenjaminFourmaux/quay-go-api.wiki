# Get a Repository
Get details of a repository

## Methods
![](https://img.shields.io/badge/-GET-blue)

## Request
```
GET http://localhost:3000/api/v1/repository/{repository}
```
- `repository` : Name of the repository with namespace (e.q. `{namespace}/{reponame}`)

## Params
Available URL parameters

| name | description | value |
| ---- | ----------- | ----- |
| `include_tags` | (Optional) Include tags details in response | `true` or `false` |
| `include_stats` | (Optional) Include repository usage stats in response | `true` or `false` | 

## Response
Return an `HTTP 200` with the [repository details](models-repository-repository_details)
```json
{
  "namespace": "youtube",
  "name": "shorts",
  "description": "",
  "kind": "image",
  "is_public": false,
  "is_organization": true,
  "is_starred": false,
  "status_token": "06e98f78-dd7d-405d-85ce-62b6fe72f70d",
  "trust_enabled": false,
  "tag_expiration_s": 1209600,
  "state": "NORMAL",
  "tags": [
    {
      "name": "latest",
      "size": 2415,
      "last_modified": "2026-06-27T14:39:05.357+02:00",
      "manifest_digest": "sha256:c766679d161d4ffe3dc4503b4c9f90b978f0d363fcedb02d1ae0cd271e645c0a"
    },
    {
      "name": "1.0",
      "size": 2415,
      "last_modified": "2026-06-27T14:43:25.989+02:00",
      "manifest_digest": "sha256:c766679d161d4ffe3dc4503b4c9f90b978f0d363fcedb02d1ae0cd271e645c0a"
    }
  ],
  "can_write": true,
  "can_admin": true,
  "stats": [
    {
      "date": "2026-07-05T00:00:00Z",
      "count": 0
    },
    {
      "date": "2026-07-06T00:00:00Z",
      "count": 0
    }
  ]
}
```

## Errors
- [`400 - Invalid Parameter Value`](errors-errors_list#invalid-parameter-value)
- [`401 - Unauthorized`](errors-errors_list#unauthorized)
- [`404 - User Or Organization Not Found`](errors-errors_list#user-or-organization-not-found)
- [`500 - Internal Server Error`](errors-errors_list#internal-server-error)
