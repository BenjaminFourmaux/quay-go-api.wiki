# Update Message Model

JSON format for an input model for update a Message

## Fields
| Name | Description | Type |
|------|-------------|------|
| `content` | Text in markdown format of the message | `string` |
| `severity` | Message severity that influence the icon and the color of the bootstrap alert. Can be `info`, `warning` or `error` | `string` |

## Example
An exemple of `update_message` JSON model for update a message
```json
{
	"content": "Maintenance scheduled for _August 23_",
	"severity": "warning",
}
```
