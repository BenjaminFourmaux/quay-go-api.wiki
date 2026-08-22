# Get an Organization Robot
Get an organization's robot account

## Methods
![](https://img.shields.io/badge/-GET-blue)

## Request
```
GET http://localhost:3000/api/v1/organization/{orgname}/robots/{robot_shortname}
```
- `orgname` : Name of the organization
- `robot_shortname` : Shortname (the name without the user/org name prefix) of the robot

## Params
_No Parameters_

## Response
Return an `HTTP 200` with the [Robot](models-robot-robot)
```json
{
	"name": "youtube+contentid",
	"description": "strike all videos",
	"created": "2026-08-15T16:34:13.753289Z",
	"last_accessed": null,
	"token": "TRD3UQWF3IMERP94YH3QZA6S8OKTNE7N622TJTS4M10SNGHFZVBBWJ1FI4YRFB6D",
	"repositories": null
}
```

## Errors
- [`401 - Unauthorized`](errors-errors_list#unauthorized)
- [`404 - Robot Not Found`](errors-errors_list#robot_not_found)
- [`404 - Organization Not Found`](errors-errors_list#organization_not_found)
- [`500 - Quay Encryption Key Not Set`](errors-errors_list#quay_encryption_key_not_set)
- [`500 - Internal Server Error`](errors-errors_list#internal-server-error)
