# Create or Update Organization Robot Federations
Create or update a organization's robot account list of federations

## Methods
![](https://img.shields.io/badge/-POST-green)

## Request
```
POST http://localhost:3000/api/v1/organization/{orgname}/robots/{robot_shortname}federation
```
- `orgname` : Name of the organization
- `robot_shortname` : Shortname (the name without the user/org name prefix) of the robot

## Params
_No Parameters_

## Body
Send a list of [Robot Federation](models-robot-robot_federation) JSON object
```json
[
	{
		"issuer": "login.microsoftonline.com",
		"subject": "sub"
	}
]
```

## Response
Return an `HTTP 200` with the list of saved [Robot Federation](models-robot-robot_federation)
```json
[
	{
		"issuer": "login.microsoftonline.com",
		"subject": "sub"
	}
]
```

## Errors
- [`401 - Unauthorized`](errors-errors_list#unauthorized)
- [`404 - Organization Not Found`](errors-errors_list#organization_not_found)
- [`404 - Robot Not Found`](errors-errors_list#robot_not_found)
- [`500 - Internal Server Error`](errors-errors_list#internal-server-error)
