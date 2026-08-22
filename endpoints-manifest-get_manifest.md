# Get a Manifest
Get a manifest

## Methods
![](https://img.shields.io/badge/-GET-blue)

## Request
```
GET http://localhost:3000/api/v1/repository/{reposiotry}/manifest/{manifestRef}
```
- `repository` : Name of the repository with namespace (e.q. `{namespace}/{reponame}`)
- `manifestRef` : SHA256 of a manifest

## Params
_No parameters_

## Response
Return an `HTTP 200` with a [manifest](models-manifest-manifest)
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

## Errors
- [`400 - Repository Invalid`](errors-errors_list#repository_invalid)
- [`401 - Unauthorized`](errors-errors_list#unauthorized)
- [`404 - Manifest Not Found`](errors-errors_list#manifest_not_found)
- [`404 - Repository Namespace Not Found`](errors-errors_list#repository_namespace_not_found)
- [`404 - Repository Not Found`](errors-errors_list#repository_not_found)
- [`500 - Internal Server Error`](errors-errors_list#internal-server-error)
