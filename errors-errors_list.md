# Errors list

List of all API error and their descriptions.

Errors are formatting in JSON following the [error models](models-error.md).

For specific endpoints/entities errors, the error `code` is prefixed with the endpoint/entity name.

## invalid_token
Happen when provide an invalide OAuth token

| | |
| - | - |
| HTTP code | `403` |
| code | `invalid_token` |
| message | The provided token is invalid or has expired |

## insufficient_scope
Happen when account (authenticated via his OAuht token) not have the permissions to perform this action

| | |
| - | - |
| HTTP code | `403` |
| code | `invalid_scope` |
| message | You not have the required permissions ({list_of_missing_required_permissions}) to perform this action |

## message_invalid_severity
Happen when you try to create/update a message with an invalid severity 

| | |
| - | - |
| HTTP code | `400` |
| code | `message_invalid_severity` |
| message | The provided severity '{wrong_severity}' is invalid. Valid severity levels are: 'info', 'warning', 'error' |

## unauthorized
Happen when call a protected endpoints (all endpoints) without credentials (OAuth token in headers)

| | |
| - | - |
| HTTP code | `401` |
| code | `unauthorized` |
| message | You cannot perform this action because your haven't provided a authentication token |

## internal server error
Lambda API error

| | |
| - | - |
| HTTP code | `500` |
| code | `internal_server_error` |
| message | A internal server error occurred | token |
