# Avatar model

JSON object for an Avatar.
Avatar have 2 type for User and for Organization.

## Fields
| Name | Description | Type |
|------|-------------|------|
| `name` | Name of the avatar (username or orgname) | `string` |
| `hash` | Sha256 hash of the avatar image | `string` |
| `color` | Hex color of the image background  | `string` |
| `kind` | Type of the avatar. Can be `user`, `team` or `org` | `string` |

## Example
An exemple of an `avatar` object for user
```json
{
	"color": "8bca4c",
	"hash": "sh256-6a71244bd3090669f47fc3bf20e18a180563e8adea9c1127ddeb969ba7fc10e0",
	"kind": "user",
	"name": "tech-ben"
}
```
