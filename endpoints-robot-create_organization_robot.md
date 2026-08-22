# Create an Organization Robot
Create a new robot account for the organization

## Methods
![](https://img.shields.io/badge/-POST-green)

## Request
```
POST http://localhost:3000/api/v1/organization/{orgname}/robots
```
- `orgname` : Name of the organization

## Params
_No Parameters_

## Body
Send a [Create Robot](models-robot-create_robot) JSON object

```json
{
	"name": "youtube+contentid",
	"description": "strike all videos",
	"created": "2026-08-15T16:34:13.753289Z",
	"unstructured_metadata": {}
}
```

## Response
Return an `HTTP 200` with the created [Robot](models-robot-robot)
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
- [`400 - Robot Name Invalid`](errors-errors_list#robot_name_invalid)
- [`400 - Robot Name Required`](errors-errors_list#robot_name_required)
- [`401 - Unauthorized`](errors-errors_list#unauthorized)
- [`404 - Organization Not Found`](errors-errors_list#organization_not_found)
- [`409 - Robot Already Exists`](errors-errors_list#robot_already_exists)
- [`500 - Internal Server Error`](errors-errors_list#internal-server-error)
