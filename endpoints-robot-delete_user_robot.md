# Delete a User Robots
Delete an robot account from the current user

## Methods
![](https://img.shields.io/badge/-DELETE-red)

## Request
```
DELETE http://localhost:3000/api/v1/user/robots/{robot_shortname}
```
- `robot_shortname` : Shortname (the name without the user/org name prefix) of the robot

## Params
_No Parameters_

## Response
Return an `HTTP 204 - No Content` in case of successful

## Errors
- [`401 - Unauthorized`](errors-errors_list#unauthorized)
- [`404 - Organization Not Found`](errors-errors_list#organization_not_found)
- [`404 - Robot Not Found`](errors-errors_list#robot_not_found)
- [`500 - Internal Server Error`](errors-errors_list#internal-server-error)
