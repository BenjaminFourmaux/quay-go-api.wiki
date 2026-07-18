# Delete a User Repository Permission
Delete a user repository permission

## Methods
![](https://img.shields.io/badge/-DELETE-red)

## Request
```
DELETE http://localhost:3000/api/v1/repository/{repository}/permissions/user/{username}
```
- `repository` : Name of the repository with namespace (e.q. `{namespace}/{reponame}`)
- `username` : Name of the user to remove permission

## Params
No parameter available

## Response
Return an `HTTP 204 No Content` in case of success

## Errors
- [`400 - Invalid Parameter Value`](errors-errors_list#invalid-parameter-value)
- [`401 - Unauthorized`](errors-errors_list#unauthorized)
- [`404 - User Or Organization Not Found`](errors-errors_list#user-or-organization-not-found)
- [`500 - Internal Server Error`](errors-errors_list#internal-server-error)
