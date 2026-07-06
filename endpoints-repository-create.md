# Create Repository
Create a repository

Create also :
- **repository permission** : For set the current user as repository admin
- **repository action count** : For log actions on the repository
- **repository search score** : For reranking in search result

## Methods
![](https://img.shields.io/badge/-POST-green)

## Request
```
POST http://localhost:3000/api/v1/repository
```

## Body
JSON body following the model [create repository](models-repository-create_repository)

```json
{
	"name": "shorts",
	"namespace": "youtube",
	"descrption": "Represent YouTube Shorts video category",
	"kind": "image",
	"is_public": true,
}
```

## Response
Return an `HTTP 201` with the created [repository](models-repository-repository)
```json
{
	"name": "shorts",
	"namespace": "youtube",
	"descrption": "Represent YouTube Shorts video category",
	"kind": "image",
	"state": "NORMAL",
	"is_public": true,
	"is_starred": false,
}
```

## Errors
- [`400 - Repository Name Invalid`](errors-errors_list#repository-name-invalid)
- [`400 - Repository Namespace Invalid`](errors-errors_list#repository-namespace-invalid)
- [`400 - Repository Kind Invalid`](errors-errors_list#repository-kind-invalid)
- [`400 - Repository Already Exists`](errors-errors_list#repository-already-exists)
- [`401 - Unauthorized`](errors-errors_list#unauthorized)
- [`404 - Repository Namespace Not Found`](errors-errors_list#repository-namespace-not-found)
- [`500 - Internal Server Error`](errors-errors_list#internal-server-error)
