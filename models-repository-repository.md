# Repository Model
JSON object for a repository

## Fields
| Name | Description | Type |
|------|-------------|------|
| `name` | Repository name | `string` |
| `namespace` | Repository namespace. Can be empty for global repository | `string` |
| `description` | Description of the repository | `string` |
| `kind` | Repository kind. Can be one of `application` or `image` | `string` |
| `state` | State of the repository. Can be one of `NORMAL`, `READ_ONLY`, `MIRROR`, `MARKED_FOR_DELETION`, `ORG_MIRROR` | `string` |
| `is_public` | Repository public visibility | `bool` |
| `is_starred` | If the current user has starred the repository | `bool` |

## Example
An exemple of `repository` object
```json
{
	"name": "shorts",
	"namespace": "youtube",
	"descrption": "Represent YouTube Shorts video category",
	"kind": "image",
	"state": "NORMAL",
	"is_public": true,
	"is_starred": false
}
```
