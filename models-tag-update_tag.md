# Update Tag Model
JSON object for update a tag

## Fields
| Name | Description | Type |
|------|-------------|------|
| `immutable` | If the tag is immuable. (optional) | `bool` |
| `expiration` | Seconds of the tag expiration. (optional) | `int` |
| `manifest_digest` | The manifest digest to which the tag should point  | `string` |

## Example
An exemple of `update tag` object
```json
{
	"immutable": false,
	"expiration": 1450000,
	"manifest_digest": "sha256:a625679d161d4ffe3dc4514c4c9f90b978f0d363fcedb02d1ae0cb761e646b1b"
}
```
