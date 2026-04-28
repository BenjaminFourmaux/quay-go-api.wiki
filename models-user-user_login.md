# User Login Model

JSON object for an User Login method

## Fields
| Name | Description | Type |
|------|-------------|------|
| `service` | Name of the login provider (ex: "github") | `string` |
| `service_identifier` | Login provider identifier | `string` |
| `metadat` | Metadata about login provider | `obj` |

## Example
An exemple of `user login` 
```json
{
	"service": "github",
	"service_identifier": "github",
	"metadata": {}
}
```
