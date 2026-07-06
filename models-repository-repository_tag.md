# Repository Tag Model
JSON object for a repository tag

Repository tag is like an image version

## Fields
| Name | Description | Type |
|------|-------------|------|
| `name` | Name of the tag (version), (e.q. `latest`, `1.0.0-alpha`) | `string` |
| `last_modified` | Date of last tag change | `string` (date in format `yyyy-MM-DDThh:mm:ss+t `) |
| `manifest_digest` | Digest (in SHA256) if the tag | `string` |
| `size` | Tag size in bits | `int` |

## Example
An exemple of `repository stat` object
```json
{
	"name": "latest",
	"last_modified": "2026-06-27T14:39:05.357+02:00",
	"manifest_digest": "sha256:c766679d161d4ffe3dc4503b4c9f90b978f0d363fcedb02d1ae0cd271e645c0a",
	"size": 2415
}
```
