# List Repositories
Get the list of repositories

## Methods
![](https://img.shields.io/badge/-GET-blue)

## Request
```
GET http://localhost:3000/api/v1/repository
```

## Params
Available URL parameters

| name | description | value |
| ---- | ----------- | ----- |
| `namespace` | (Optional) Filter on repository from a namespace | string value |
| `is_public` | (Optional) Filter result on repository public visibility | `true` or `false` |
| `is_starred` | (Optional) Filter result on starred repository  | `true` or `false` |

## Response
Return an `HTTP 200` with the list of [repositories](models-repository-repository)
```json
[
	{
		"name": "shorts",
		"namespace": "youtube",
		"descrption": "Represent YouTube Shorts video category",
		"kind": "image",
		"state": "NORMAL",
		"is_public": true,
		"is_starred": false
	}
]
```

## Errors
- [`400 - Invalid Parameter Value`](errors-errors_list#invalid-parameter-value)
- [`401 - Unauthorized`](errors-errors_list#unauthorized)
- [`404 - User Or Organization Not Found`](errors-errors_list#user-or-organization-not-found)
- [`500 - Internal Server Error`](errors-errors_list#internal-server-error)
