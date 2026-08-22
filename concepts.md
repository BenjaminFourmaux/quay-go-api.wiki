# Concepts

Descriptions of Quay concepts 

## Organization

An Organization in Quay, can be compared to a project. It's a grouping of images from the same project, the same team ....

The organization is the image's  namespace (ex : `busybox:8.3` => `my-org/busybox:8.3`)

Users can access to an organization if their are in a organization's team.

### Organization Team

 An organization team is a group of user (or [robot account](#robot-account)) with a role on the organization.

In Quay a team is only for an organization, relation `1:n`. An organization can have multiple team, but a team belongs to one organization.

Team Role can be : 
- `admin` : Users in a team with this role, can administrate the organization, like edited the description, add or remove teams, remove or edit repositories.
- `write` : Users in a team with this role, can create (push) repositories images and edit them.
- `read` : Users in a team with this role, can only view repositories (pull) images.

## Registry

A registry is a collection of [repositories](#repository) like a telephone directory.

[Quay](https://quay.io) and [Docker Hub](https://hub.docker.com) are registries.

## Repository

A repository is a collection of various versions (named: tag) of the same image.

A image repository come from a [registry](#registry)

Example :
```
 docker.io/mongo:8.0.8-alpine
└────┬────┘└──┬─┘└─────────┬─┘
 registry   repository    tag
 
 
 quay.lan/my-org/pgadmin:4.4.3
└───┬───┘└──────┬───────┘└────┴──────┐
registry  repository (namespaced)   tag
```

## Robot Account

A robot account, is like a user account but used by robot/api

A robot account can connect with a token to quay and automatically perform actions like, pull images (**Used in Kubernetes**), push images (CI/CD Pipeline) or other user' actions.

Robot account are namespaces (like a image) with the name of the user/organization it belongs to as prefix.
Example : `my-org+terminator` or `johdoe+atlas`

Robot Account has **no password**, only a OAuth Token for authentication.
