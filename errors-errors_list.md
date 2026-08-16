# Errors list

List of all API error and their descriptions.

Errors are formatting in JSON following the [error models](models-error).

For specific endpoints/entities errors, the error `code` is prefixed with the endpoint/entity name.

## Common errors

### internal_server_error
Lambda API error

| | |
| - | - |
| HTTP code | `500` |
| code | `internal_server_error` |
| message | An Internal Server Error was throw |

### unauthorized
Happens when call a protected endpoints (all endpoints) without credentials (OAuth token in headers)

| | |
| - | - |
| HTTP code | `401` |
| code | `unauthorized` |
| message | You cannot perform this action because your haven't provided a authentication token |

### insufficient_role
Happens when trying to execute an action but you have insufficient_role

| | |
| - | - |
| HTTP code | `403` |
| code | `insufficient_role` |
| message | You cannot perform this action because your haven't correct role |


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

### bad_request

| | |
| - | - |
| HTTP code | `403` |
| code | `bad_request` |
| message | {msg} |

### invalid_parameter_value
Happens when you provide invalid value (or value type) in URL parameters

| | |
| - | - |
| HTTP code | `400` |
| code | `invalid_parameter_value`
| message | The provided parameter '{param name}' has an invalid value. Allowed values: {list of allowed value} |

### current_user_not_found
The current user (from token) not found

| | |
| - | - |
| HTTP code | `404` |
| code | `current_user_not_found`
| message | The current user does not exist |

### request_body_invalid
The request body is invalid and not respect the model

| | |
| - | - |
| HTTP code | `404` |
| code | `invalid_request_body`
| message | The request body is invalid |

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


## Team errors
team-related errors

### team_not_found

| | |
| - | - |
| HTTP code | `404` |
| code | `team_not_found`
| message | The team '{teamname}' does not exist |

### team_already_exists
Happens when you try to create a team in a organization but the team already exist

| | |
| - | - |
| HTTP code | `409` |
| code | `team_already_exists`
| message | A team with this name already exists |

### team_name_required

| | |
| - | - |
| HTTP code | `400` |
| code | `team_name_required`
| message | Team name is required |

### team_name_invalid
Happens when you create a team with an invalid name

| | |
| - | - |
| HTTP code | `400` |
| code | `tem_name_invalid`
| message | Team name is invalid. Must be alphanumeric, all lowercase, at least 2 characters long and at most 255 characters long |

### team_role_invalid
Happens when you create/update a team with an invalid role name

| | |
| - | - |
| HTTP code | `400` |
| code | `team_role_invalid`
| message | Team role is invalid. Must be one of 'member', 'admin' or 'creator' |

## Members errors
Team member-related errors

### member_already_in_team
Happens when you try to add a user to a team but there is already in

| | |
| - | - |
| HTTP code | `409` |
| code | `member_already_in_team`
| message | The user is already a member of this team |

### member_not_in_team

| | |
| - | - |
| HTTP code | `409` |
| code | `member_not_in_team`
| message | The user is not a member of this team |

## User errors
User-related errors

### user_not_found

| | |
| - | - |
| HTTP code | `404` |
| code | `user_not_found`
| message | The user '{username}' does not exist |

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

### repository_namespace_invalid

| | |
| - | - |
| HTTP code | `400` |
| code | `repository_namespace_invalid`
| message | Repository namespace is invalid. Must be alphanumeric, all lowercase, at least 2 characters long and at most 255 characters long |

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

## Tag errors
Tag-related errors

### tag_not_found
The specified tag is not found in the specified repository

| | |
| - | - |
| HTTP code | `404` |
| code | `tag_not_found` |
| message | Tag '{tag}' not found in the repository '{repository}' |

### tag_name_invalid

| | |
| - | - |
| HTTP code | `400` |
| code | `tag_name_invalid` |
| message | Tag '{tag}' is invalid. It must match the pattern '\^[\w][\w.-]{0,127}$' |

### invalid_expiration_date

| | |
| - | - |
| HTTP code | `400` |
| code | `tag_expiration_invalid` |
| message | Expiration date '{date}' is invalid it must be a future date |

## Manifest errors
Tag manifest-related errors

### manifest_not_found
When searching a manifest in a repository with is sha256

| | |
| - | - |
| HTTP code | `404` |
| code | `manifest_not_found` |
| message | Manifest '{manifest}' not found in the repository '{repository}' |

### manifest_label_not_found

| | |
| - | - |
| HTTP code | `404` |
| code | `manifest_label_not_found` |
| message | Manifest label '{label id}' not found for manifest {manifest} in the repository '{repository}' |

## Prototype errors
Prototype-related errors

### protype_not_found

| | |
| - | - |
| HTTP code | `404` |
| code | `prototype_not_found` |
| message | The Prototype '{prototype uuid}' not found |

### prototype_delegate_kind_invalid
Happens when you trying to create a new prototype but the kind of the section delegate is invalid

| | |
| - | - |
| HTTP code | `400` |
| code | `prototype_delegate_kind_invalid` |
| message | Prototype delegate kind '{kind}' is invalid. Valid kinds are 'user' and 'team' |

### prototype_already_exists
Happens when you trying to insert a prototype but another prototype with same rule (delegate + activating user + scope) already exists.

| | |
| - | - |
| HTTP code | `409` |
| code | `prototype_already_exists` |
| message | The prototype already exists with id '{uuid}' |

## Robot errors
Robot account-related errors

### robot_name_required
Create a robot account without a name

| | |
| - | - |
| HTTP code | `400` |
| code | `robot_name_required` |
| message | Robot name is required |

### robot_name_invalid
Create a robot account with an invalid name

| | |
| - | - |
| HTTP code | `400` |
| code | `robot_name_invalid` |
| message | Robot name is invalid. It must follow the pattern: {regex} |

### robot_already_exists
Create a robot that already exists

| | |
| - | - |
| HTTP code | `409` |
| code | `robot_already_exisits` |
| message | A robot with the name {name} already exists |

### robot_not_found
The robot not found

_Variant with ID_

| | |
| - | - |
| HTTP code | `404` |
| code | `robot_not_found` |
| message | No robot found with the name {name} |

### federation_invalid_issuer
Create a robot account federation with invalid issuer

| | |
| - | - |
| HTTP code | `400` |
| code | `federation_invalid_issuer` |
| message | Required Federation issuer is invalid or missing |

### federation_invalid_subject
Create a robot account federation with an invalid subject

| | |
| - | - |
| HTTP code | `400` |
| code | `federation_invalid_subject` |
| message | Required Federation subject is invalid or missing |

### federation_issuer_must_be_url
Create a robot account federation with a non url issuer

| | |
| - | - |
| HTTP code | `400` |
| code | `federation_issuer_must_be_url` |
| message | Issuer must be a URL (http:// or https://) |

## Quay errors
Errors when calling the (official) Quay API 

### quay_url_not_set
Happens when you calling an endpoint that use the official Quay Registry for getting informations but the Quay instance URL is not provide in environment variable in this API

| | |
| - | - |
| HTTP code | `500` |
| code | `quay_url_not_set` |
| message | QUAY_URL environment variable is not set |

### quay_api_error
Happens when an error throw in the call to the official Quay API

| | |
| - | - |
| HTTP code | `500` |
| code | `quay_api_error` |
| message | [HTTP {http error code}] {quay error} |
