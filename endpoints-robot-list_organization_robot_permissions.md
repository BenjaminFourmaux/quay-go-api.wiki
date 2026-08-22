# List a Organization Robot Permissions
List a organization robot account permissions

## Methods
![](https://img.shields.io/badge/-GET-blue)

## Request
```
GET http://localhost:3000/api/v1/organization/{orgname}/robots/{robot_shortname}/permissions
```
- `orgname` : Name of the organization
- `robot_shortname` : Shortname (the name without the user/org name prefix) of the robot

## Params
_No Parameters_

## Response
Return an `HTTP 200` with the list [Robot Permissions](models-robot-robot_permission)
```json
[
	{
		"repository": {
			"name": "youtube",
			"is_public": true
		},
		role: "read"
	}
]
```

## Errors
- [`401 - Unauthorized`](errors-errors_list#unauthorized)
- [`404 - Organization Not Found`](errors-errors_list#organization_not_found)
- [`404 - Robot Not Found`](errors-errors_list#robot_not_found)
- [`500 - Internal Server Error`](errors-errors_list#internal-server-error)
