# Repository Details Model
JSON object for a repository details

## Fields
| Name | Description | Type |
|------|-------------|------|
| `name` | Repository name | `string` |
| `namespace` | Repository namespace. Can be empty for global repository | `string` |
| `description` | Description of the repository | `string` |
| `kind` | Repository kind. Can be one of `application` or `image` | `string` |
| `state` | State of the repository. Can be one of `NORMAL`, `READ_ONLY`, `MIRROR`, `MARKED_FOR_DELETION`, `ORG_MIRROR` | `string` |
| `is_organization` | If the repository is attached to an organization | `bool` |
| `is_public` | Repository public visibility | `bool` |
| `is_starred` | If the current user has starred the repository | `bool` |
| `status_token` | Badge token | `string` (GUID) |
| `tag_expiration_s` | Tag expiration in seconds | `int` |
| `trust_enable` | If the repository is trusted | `bool` |
| `stats` | Repository usage stats | list of [repository stats](models-repository-repository_stat) |
| `tags` | Tags of the repository | list of [repository tags](models-repository-repository_tag) |

## Example
An exemple of `repository` object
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
