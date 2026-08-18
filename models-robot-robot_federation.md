# Robot Federation Model
JSON object for a robot federation

Can use to create/update or get a robot federation.

Stored as metadata JSON.

## Fields
| Name | Description | Type |
|------|-------------|------|
| `issuer` | Urls (http:// or https://) of the OAuth issuer | `string` (url) |
| `subject` | OAuth subject | `string` |

## Example
An exemple of `robot federation` object
```json	
{
	"issuer": "https://login.microsoftonline.com",
	"subject": "sub"
}
```