# System Architecture

![Recyclone architecture](https://raw.githubusercontent.com/dropchop-com/recyclone/4ec9266f62f3b34cc231cdcb3d82eaaf5797033c/docs/img/Recyclone.svg "Architecture")

## High-Level Architecture

**Client**: Clients interact with our system through an OpenAPI-compliant interface which facilitates clear and structured communication of requests and responses.

**JAX-RS Container**: This layer handles incoming API requests. Key operations performed here include:

- Authentication and authorization
- Parameter extraction
- Context creation
- Exception mapping

## Core Components

**DtoResource**:

- **Responsibilities**: Acts as the primary resource class handling API requests.
- **Dependencies**: Injects `ExecContent` which includes `MyDtos`, `MyParams` and `SecurityData`.
- **Flow**: Receives processed request from the JAX-RS container and forwards them to `ServiceImpl`.

**ServiceImpl**:

- **Responsibilities**: Implements the business logic of the application.
- **Inheritance**: Extends generic service API interfaces that utilize DTO (Data Transfer Object) models extending from Model API interfaces.
- **Functionality**: Utilizes Mapper API interfaces to convert DTOs to Entity models appropriate for repository interactions.
- **Flow**: Calls MyRepository to interact with the database and receives data which is then processed and sent back up the chain.

**Repository**:

- **Responsibilities**: Handles data persistence and retrieval.
- **Inheritance**: Extends Repository API interfaces which are tailored to interact with Entity models.
- **Functionality**: Performs database operations required by MyServiceImpl and returns data for further processing or final response construction.

