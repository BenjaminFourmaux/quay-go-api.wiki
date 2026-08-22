# Regenerate User Robot Token
Regenerate the token of an user robot account

## Methods
![](https://img.shields.io/badge/-POST-green)

## Request
```
POST http://localhost:3000/api/v1/user/robots/{robot_shortname}/regenerate
```
- `robot_shortname` : Shortname (the name without the user/org name prefix) of the robot

## Params
_No Parameters_

## Response
Return an `HTTP 200` with the new [Robot Token](models-robot-robot_token)
```json
{
	"token": "TRD3UQWF3IMERP94YH3QZA6S8OKTNE7N622TJTS4M10SNGHFZVBBWJ1FI4YRFB6D"
}
```

## Errors
- [`401 - Unauthorized`](errors-errors_list#unauthorized)
- [`500 - Internal Server Error`](errors-errors_list#internal-server-error)
