# Manifest Label Model
JSON object for a manifest label
A label is a pair of key-value that can store information

## Fields
| Name | Description | Type |
|------|-------------|------|
| `id` | UUID of the label | `string (UUID)` |
| `key` | Key of the label | `string` |
| `value` | Label value | `string` |
| `source_type` | Source of the label. Can be `manifest`, `api` or `internal` | `string` |
| `media_type` | Media type of the label. Can be only `text/plain` | `string` |

## Example
An exemple of `manifest label` object
```json	
{
	"id": "faf56a42-fb58-418a-bb0e-a21a34e32ef4",
    "key": "channel",
    "value": "jawed",
    "source_type": "api",
    "media_type": "text/plain"
}
```
