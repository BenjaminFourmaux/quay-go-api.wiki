# Manifest Model
JSON object for a manifest

## Fields
| Name | Description | Type |
|------|-------------|------|
| `digest` | SHA256 of the manifest | `string` |
| `is_manifest_list` | If this manifest is a list of manifest | `bool` |
| `manifest_data` | Manifest data | `string` |
| `config_media_type` | Manifest media type | `string` |
| `layers` | List of layers | [List of Manifest Layer](models-manifest-manifest_layer) |

## Example
An exemple of `manifest` object
```json	
{
"digest": "sha256:c766679d161d4ffe3dc4503b4c9f90b978f0d363fcedb02d1ae0cd271e645c0a",
  "is_manifest_list": false,
  "manifest_data": "{\n   \"schemaVersion\": 2,\n   \"mediaType\": \"application/vnd.docker.distribution.manifest.v2+json\",\n   \"config\": {\n      \"mediaType\": \"application/vnd.docker.container.image.v1+json\",\n      \"size\": 577,\n      \"digest\": \"sha256:e2ac70e7319a02c5a477f5825259bd118b94e8b02c279c67afa63adab6d8685b\"\n   },\n   \"layers\": [\n      {\n         \"mediaType\": \"application/vnd.docker.image.rootfs.diff.tar.gzip\",\n         \"size\": 2415,\n         \"digest\": \"sha256:4f55086f7dd096d48b0e49be066971a8ed996521c2e190aa21b2435a847198b4\"\n      }\n   ]\n}",
  "config_media_type": "application/vnd.docker.container.image.v1+json",
  "layers": [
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
    },
    {
      "index": 1,
      "compressed_size": 32,
      "is_remote": false,
      "urls": null,
      "command": [
        "CMD [\"/hello\"]"
      ],
      "comment": "buildkit.dockerfile.v0",
      "author": null,
      "blob_digest": "sha256:a3ed95caeb02ffe68cdd9fd84406680ae93d633cb16422d00e8a7c22955b46d4",
      "created_datetime": "2026-03-23T21:33:59Z"
    }
  ]
}
```
