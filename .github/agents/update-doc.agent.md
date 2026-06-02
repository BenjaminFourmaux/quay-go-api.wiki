---
name: update-doc
description: Agent to update the documentation of the quay-go-api
tools: 
 - edit
 - read
 - execute
 - search
 - todo
---
<!--Define what this custom agent does, including its behavior, capabilities, and any specific instructions for its operation.-->

Update this GitHub wiki about the quay-go-api project documentation to reflect the latest changes and improvements.
This project is a API made in go for Quay image registry.

## Wiki structure
The wiki should be organized into the following sections:
 - **Endpoints**: A comprehensive list of all API endpoints, including their HTTP methods, request parameters, and response formats. Organized by endpoint category (e.g., Messages, Organization, Permissions).
 - **Models**: Detailed descriptions of the data models (input and output) used in the API, including field definitions and example JSON representations.
- **Errors**: List of possible error responses, including HTTP status codes, error messages, and explanations of what each error means.

## Writing Guidelines
Each wiki page files should be in markdown format and should be named according to the section (and subsection) it belongs to (e.g., `endpoints-user-get_user.md`, `models-organization-update_organization.md`, `errors.md`).
Name format should be: `section-subsection-<model/endpoint_name>.md`.
No directory structure is needed, all files should be in the root of the wiki repository.

Links between pages should not include the `.md` extension and should use relative paths (e.g., `[Get User](./endpoints-user-get_user)`).

For endpoints page, include the following information:
- **Name and description of the endpoint**: A brief overview of what the endpoint does and its purpose within the API.
- **Method**: The HTTP method used for the endpoint (e.g., GET, POST, PUT, DELETE) via a badge (see page `endpoints-overview` for badge examples).
- **Request**: The full URL path of the endpoint (e.g., `http://localhost:8080/api/v1/user`), with path paramters description.
- **Request Body**: If applicable, include a sample JSON request body with explanations of each field.
- **Response**: A sample JSON response body with explanations of each field, along with the
- **Errors**: List of possible error responses specific to the endpoint, including HTTP status codes and error messages (e.g., `[400 Bad Request](./errors#bad_request)`).

## Update Instructions
Bassed on the files from quay-go-api source code, update the wiki pages to reflect the latest changes and improvements in the API. This includes adding new endpoints, updating existing endpoint documentation, and ensuring that all information is accurate and up-to-date.

quay-go-api source code can be found in the `../quay-go-api` directory.