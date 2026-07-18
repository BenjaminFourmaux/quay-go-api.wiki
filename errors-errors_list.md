# Errors list

List of all API error and their descriptions.

Errors are formatting in JSON following the [error models](models-error).

For specific endpoints/entities errors, the error `code` is prefixed with the endpoint/entity name.

## Common errors

### invalid_token
Happens when provide an invalide OAuth token

| | |
| - | - |
| HTTP code | `403` |
| code | `invalid_token` |
| message | The provided token is invalid or has expired |

### insufficient_scope
Happens when account (authenticated via his OAuht token) not have the permissions to perform this action

| | |
| - | - |
| HTTP code | `403` |
| code | `invalid_scope` |
| message | You not have the required permissions ({list_of_missing_required_permissions}) to perform this action |

### message_invalid_severity
Happens when you try to create/update a message with an invalid severity 

| | |
| - | - |
| HTTP code | `400` |
| code | `message_invalid_severity` |
| message | The provided severity '{wrong_severity}' is invalid. Valid severity levels are: 'info', 'warning', 'error' |

### unauthorized
Happens when call a protected endpoints (all endpoints) without credentials (OAuth token in headers)

| | |
| - | - |
| HTTP code | `401` |
| code | `unauthorized` |
| message | You cannot perform this action because your haven't provided a authentication token |

### internal server error
Lambda API error

| | |
| - | - |
| HTTP code | `500` |
| code | `internal_server_error` |
| message | A internal server error occurred token |

### invalid_parameter_value
Happens when you provide invalid value (or value type) in URL parameters

| | |
| - | - |
| HTTP code | `400` |
| code | `invalid_parameter_value`
| message | The provided parameter '{param name}' has an invalid value. Allowed values: {list of allowed value} |

## Messages errors
Messages-related errors

### message_invalid_severity
Happens when you trying to create/update a message with an invalid severity type

| | |
| - | - |
| HTTP code | `400` |
| code | `message_invalid_severity` |
| message | The provided severity '{severity}' is invalid. Valid severity levels are: 'info', 'warning', 'error' |

## Organizations errors
Organizations-related errors

### organization_not_found
When the specified organization was not found

| | |
| - | - |
| HTTP code | `404` |
| code | `organization_not_found` |
| message | The organization '{orgname}' does not exist |

### user_or_organization_not_found
When the specified user or organization was not found

| | |
| - | - |
| HTTP code | `404` |
| code | `user_or_organization_not_found` |
| message | The user or organization '{name}' does not exist |

### user_or_organization_already_exists
When trying to create a user/organization which has the same name of an existing user/organization

| | |
| - | - |
| HTTP code | `409` |
| code | `user_or_organization_already_exists` |
| message | A user or organization with this name already exists |

### organization_name_invalid
When trying to create an organization with an invalid name

| | |
| - | - |
| HTTP code | `400` |
| code | `organization_name_invalid` |
| message | Organization name is invalid. Must be alphanumeric, all lowercase, at least 2 characters long and at most 255 characters long |

### organization_email_invalid
When trying to update an organization with an invalid email address

| | |
| - | - |
| HTTP code | `400` |
| code | `organization_email_invalid` |
| message | Organization email is invalid |

### organization_tag_expiration_invalid
When trying to update an organization with an invalid tag expiration

| | |
| - | - |
| HTTP code | `400` |
| code | `organization_tag_expiration_invalid` |
| message | Tag expiration must be greater than or equal to 0 |

### user_not_organization_owner
Happens when you trying to perform an action on an organization without permissions

| | |
| - | - |
| HTTP code | `403` |
| code | `user_not_organization_owner` |
| message | The user is not the owner of this organization |

## Repository errors
Repository-related errors

### repository_name_invalid
Happens when provide an invalid repository name

| | |
| - | - |
| HTTP code | `400` |
| code | `repository_name_invalid` |
| message | Repository name is invalid. It must use lowercase letters and digits, may include separators ('.', '_', '__', or '-'), may use '/' between name components, each component must start and end with a letter or digit, and the full name must be at most 255 characters long |

### repository_namespace_invalid
Happens when provide an invalid repository namespace

| | |
| - | - |
| HTTP code | `400` |
| code | `repository_namespace_invalid` |
| message | Repository namespace is invalid. Must be alphanumeric, all lowercase, at least 2 characters long and at most 255 characters long |

### repository_kind_invalid
Happens when provide an invalid repository kind

| | |
| - | - |
| HTTP code | `400` |
| code | `repository_kind_invalid` |
| message | Repository kind is invalid. Valid kinds are 'image' and 'application' |

### repository_already_exists
Happens when you trying to create a repository with the same name and namespace from an existing one

| | |
| - | - |
| HTTP code | `400` |
| code | `repository_already_exists` |
| message | Repository already exists 

### repository_namespace_not_found
Happens when you try to find or create a repository with a non existant namespace name

| | |
| - | - |
| HTTP code | `404` |
| code | `repository_namespace_not_found` |
| message | The namespace '{namespace}' does not exist. Provide a valid user or organization name |

## Repository Permission errors
Repository permission-related errors

### repository_permission_not_found
Happens when getting/updating/deleting a non-existing repository permission for a User or a Team

| | |
| - | - |
| HTTP code | `404` |
| code | `repository_permission_not_found` |
| message | Repository permission not found for {user|team} : '{name}' |

### repository_permission_role_invalid
Happens when updating a repository permission with invalide role name

| | |
| - | - |
| HTTP code | `400` |
| code | `repository_permission_role_invalid` |
| message | Repository permission role '{invalid_role}' is invalid. Valid roles are 'admin', 'write', and 'read' |

