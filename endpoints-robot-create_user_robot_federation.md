# Create or Update User Robot Federations
Create or update a user's robot account list of federations

## Methods
![](https://img.shields.io/badge/-POST-green)

## Request
```
POST http://localhost:3000/api/v1/user/robots/{robot_shortname}federation
```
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
- [`404 - Robot Not Found`](errors-errors_list#robot_not_found)
- [`404 - User Not Found`](errors-errors_list#user_not_found)
- [`500 - Internal Server Error`](errors-errors_list#internal-server-error)
