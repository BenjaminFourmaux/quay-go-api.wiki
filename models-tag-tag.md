# Tag Model
JSON object for a repository tag

## Fields
| Name | Description | Type |
|------|-------------|------|
| `name` | Name of the tag | `string` |
| `reversion` | Is this tag is a reversion version | `bool` |
| `start_ts` | Tag validity start date | `string` (datetime) |
| `end_ts` | Tag validity end date | `nullable string` (datetime) |
| `manifest_digest` | Manifest digest (sha256) | `string` |
| `is_manifest_list` | If this tag is a manifest list | `bool` |
| `size` | Image size in bytes | `int` |
| `last_modified` | Date of the last modification on this tag | `string` (datetime) |

## Example
An exemple of `tag` object
```json
{
	"name": "latest",
	"reversion": false,
	"start_ts": "2026-06-27T14:39:05.357+02:00",
	"end_ts": null,
	"manifest_digest": "sha256:c766679d161d4ffe3dc4503b4c9f90b978f0d363fcedb02d1ae0cd271e645c0a",
	"is_manifest_list": false,
	"size": 2415,
	"last_modified": "2026-06-27T14:39:05.357+02:00"
}
```
