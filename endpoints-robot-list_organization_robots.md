# List Organization Robots
Get the list of current organization's robot account

## Methods
![](https://img.shields.io/badge/-GET-blue)

## Request
```
GET http://localhost:3000/api/v1/organization/{orgname}/robots
```
- `orgname` : Name of the organization

## Query Params
| Name | Description | Type | Required |
|------|-------------|------|----------|
| `token` | Include robot's token (default `false`) | `boolean` | No |
| `repositories` | Include the list of repositories this robot can access (default `false` ) | `boolean` | No |

## Response
Return an `HTTP 200` with the list of  organization's [Robot](models-robot-robot)
```json
[
  {
	"name": "youtube+contentid",
	"description": "strike all videos",
	"created": "2026-08-15T16:34:13.753289Z",
	"last_accessed": null,
	"token": "TRD3UQWF3IMERP94YH3QZA6S8OKTNE7N622TJTS4M10SNGHFZVBBWJ1FI4YRFB6D",
	"repositories": null
  }
]
```

## Errors
- [`401 - Unauthorized`](errors-errors_list#unauthorized)
- [`404 - Organization Not Found`](errors-errors_list#organization_not_found)
- [`500 - Internal Server Error`](errors-errors_list#internal-server-error)
