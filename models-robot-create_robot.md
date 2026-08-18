# Create Robot Model
JSON object for create a robot

## Fields
| Name | Description | Type |
|------|-------------|------|
| `name` | Name of the robot (_robot_shortname_) | `string` |
| `desciption` | (Optional) Description of the robot account | `string` |
| `unstructured_metadata` | (Optional) JSON of metadata | `object` |

## Example
An exemple of `create robot` object
```json	
{
	"name": "youtube+contentid",
	"description": "strike all videos",
	"created": "2026-08-15T16:34:13.753289Z",
	"unstructured_metadata": null
}
```