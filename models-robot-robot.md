# Robot Model
JSON object for robot

## Fields
| Name | Description | Type |
|------|-------------|------|
| `name` | Name of the robot (_in format: suffix+robot_shortname_) | `string` |
| `desciption` | (Optional) Description of the robot account | `string` |
| `created` | Datetime of the robot's creation | `string` (datetime) |
| `last_accessed` | (Optional) Date of the last accessed. `null` if the robot doesn't accessed | `string` (datetime) |
| `token` | (Optional) Robot account access token | `string` |
| `repositories` | (Optional) List of repository the robot can access | `list of string` |

## Example
An exemple of `robot` object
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