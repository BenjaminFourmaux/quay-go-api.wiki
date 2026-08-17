# Manifest Layer Model
JSON object for a manifest layer

## Fields
| Name | Description | Type |
|------|-------------|------|
| `index` | Position index of the layer in the image | `int` |
| `compressed_size` | Size of the layer in bytes | `int` |
| `is_remote` | If this layer is a remote layer | `bool` |
| `urls` | List of urls | `nullable list of string` |
| `command` | Container entrypoint command | `list of string` |
| `comment` | Dockerfile comment | `string` |
| `author` | Author of the layer | `nullable string` |
| `blob_digest` | Digest of the layers (SHA256) | `string` |
| `created_datetime` | Date of the layer creation | `string (datetime)` |

## Example
An exemple of `manifest layer` object
```json	
{
  "index": 0,
  "compressed_size": 2415,
  "is_remote": false,
  "urls": null,
  "command": [
	"COPY hello / # buildkit"
  ],
  "comment": "buildkit.dockerfile.v0",
  "author": null,
  "blob_digest": "sha256:4f55086f7dd096d48b0e49be066971a8ed996521c2e190aa21b2435a847198b4",
  "created_datetime": "2026-03-23T21:33:59Z"
}
```
