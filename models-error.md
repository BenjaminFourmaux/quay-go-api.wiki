# Error Model

JSON object for an API error

## Fields
| Name | Description | Type |
|------|-------------|------|
| `error` | Top level field to indicate an error in the request via body response | `obj` |
| `code` | Error code, name of the error | `string` |
| `message` | Error message indicate what's wrong | `string` |

See [Errors List](errors-errors_list.md) for more details about different error code.

## Example
An exemple of `message_invalid_severity` error when enter an invalid Message severity
```json
{
	"error": {
		"code": "message_invalid_severtity",
		"message": "The provided severity '{invalid_serverity}' is invalid. Valid severity levels are: 'info', 'warning', 'error'"
	}
}
```
