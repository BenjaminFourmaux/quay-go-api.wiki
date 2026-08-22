# Get a Prototype
Get an organization prototype by its ID

## Methods
![](https://img.shields.io/badge/-GET-blue)

## Request
```
GET http://localhost:3000/api/v1/organization/{orgname}/prototypes/{prototypeId}
```
- `orgname` : Name of the organization
- `prototypeId` : Id (UUID) of a organization's prototype

## Params
_No Params_

## Response
Return an `HTTP 200` with the created [Prototype](models-prototype-prototype)
```json
{
	"id": "87759319-afab-46ce-8f9b-9af5e2c2077c",
	"role": "read",
	"activating_user": {
	  "name": "tech-ben",
	  "is_robot": false,
	  "kind": "user",
	  "is_org_member": true,
	  "avatar": {
		"name": "tech-ben",
		"hash": "3a2d9104de02421d5f5fd1c67b2da4046e711f973970f9b18fcc72ecfd5d1651",
		"color": "#f7b6d2",
		"kind": "user"
	  }
	},
	"delegate": {
	  "name": "amixem",
	  "is_robot": false,
	  "kind": "user",
	  "is_org_member": false,
	  "avatar": {
		"name": "amixem",
		"hash": "cc0b683e35534b765066a4667becbbed7008350166f9251d9cd1d518b9059f7b",
		"color": "#c49c94",
		"kind": "user"
	  }
	}
}
```

## Errors
- [`401 - Unauthorized`](errors-errors_list#unauthorized)
- [`404 - Organization Not Found`](errors-errors_list#organization_not_found)
- [`404 - Prototype Not Found`](errors-errors_list#prototype_not_found)
- [`500 - Internal Server Error`](errors-errors_list#internal-server-error)
