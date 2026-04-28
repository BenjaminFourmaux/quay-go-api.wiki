# Message Model

JSON format for a Message

## Fields
| Name | Description | Type |
|------|-------------|------|
| `content` | Text in markdown format of the message | `string` |
| `media_type` | Type of the media (always `text/markdown` for Message) | `string` |
| `severity` | Message severity that influence the icon and the color of the bootstrap alert. Can be `info`, `warning` or `error` | `string` |
| `uuid` | Unique ID of the Message ressource | `string` (GUID 4) |

## Example
An exemple of `message` JSON
```json
{
	"content": "This is **dev** env",
	"media_type": "text/markdown",
	"severity": "info",
	"uuid": "f7d7397a-5558-4f90-a66a-32c8ae536126"
}
```
