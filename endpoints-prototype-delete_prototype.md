# Delete a Prototype
Delete an organization prototype by its ID

## Methods
![](https://img.shields.io/badge/-DELETE-red)

## Request
```
DELETE http://localhost:3000/api/v1/organization/{orgname}/prototypes/{prototypeId}
```
- `orgname` : Name of the organization
- `prototypeId` : Id (UUID) of a organization's prototype

## Params
_No Params_

## Response
Return an `HTTP 204 - No Content` in case of successful

## Errors
- [`401 - Unauthorized`](errors-errors_list#unauthorized)
- [`404 - Organization Not Found`](errors-errors_list#organization_not_found)
- [`404 - Prototype Not Found`](errors-errors_list#prototype_not_found)
- [`500 - Internal Server Error`](errors-errors_list#internal-server-error)
