# Update Organization Model
JSON object for update an Organization

## Fields
| Name | Description | Type |
|------|-------------|------|
| `email` | (Mandatory) Organization email address  | `string` |
| `invoice_email` | (Mandatory) If the organization have invoice email | `bool` |
| `invoice_email_address` | (Mandatory) The organization invoice email address | `string` |
| `tag_expiration_s` | (Mandatory) Tag expiration in seconds | `int` |

## Example
An exemple of `create organization` object
```json
{
	"email": "string",
	"invoice_email": true,
	"invoice_email_address": "string",
	"tag_expiration_s": 0
}
```
