# Create Repository Model
JSON object for create a repository

## Fields
| Name | Description | Type |
|------|-------------|------|
| `name` | Repository name | `string` |
| `namespace` | Repository namespace. Can be empty for global repository | `string` |
| `description` | Description of the repository | `string` |
| `kind` | Repository kind. Can be one of `application` or `image` | `string` |
| `is_public` | Repository public visibility | `bool` |

## Example
An exemple of `create repository` object
```json
{
	"name": "shorts",
	"namespace": "youtube",
	"descrption": "Represent YouTube Shorts video category",
	"kind": "image",
	"is_public": true,
}
```
