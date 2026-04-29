# Role and Permissions

This part describe roles and permission (RBAC) in Quay registry.

Some endpoints require specific roles (scopes) to perform actions.

## `repo:read`
View all visible repositories

This application will be able to view and pull all repositories visible to the granting user

## `repo:write`
Read/Write to any accessible repositories

This application will be able to view, push and pull to all repositories to which the granting user has write access

## `repo:admin`
Administer Repositories

This application will have administrator access to all repositories to which the granting user has access

## `repo:create`
Create Repositories

This application will be able to create repositories in all namespaces that the granting user is allowed to create repositories

## `user:read`
Read User Information

This application will be able to read user information such as username and email address

## `user:admin`
Administer User

This application will be able to administer your account including creating robots and granting them permissions to your repositories. You should have absolute trust in the requesting applications before granting this permission.

## `org:admin`
Administer Organization

 This application will be able to administer your organizations including creating robots, creating teams, adjusting team membership, and changing billing settings. You should have absolute trust in the requesting application before granting this permission

## `direct_user_login`
Full access

This scope should not be available to Oauth applications.
Never approve a request for this scope !

## `super:user`
Super User Access

This application will be able to administer your installation including managing users, managing organizations and other features found in the superuser panel. You should have absolute trust in the requesting application before granting this permission

