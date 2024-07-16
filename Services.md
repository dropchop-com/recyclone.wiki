# Overview

The `RecycloneCrudServiceImpl` framework provides a robust implementation for handling CRUD (Create, Read, Update, Delete) operations on data entities across the Recyclone application. It leverages a combination of Java programming techniques, integration with data repositories, and detailed access control to manage data effectively and securely.

# Purpose

The purpose of the `RecycloneCrudServiceImpl` is to offer a standardized approach to:

- Retrieve data efficiently using dynamic context-driven queries.
- Perform secure and controlled modifications to data.
- Manage entity lifecycle states (active, deactivated, etc.).
- Provide consistent response structures through the application.

# Interfaces and Implementations

```
CrudService<D extends Dto>
```

This generic interface defines the basic CRUD operations that can be performed on DTOs (Data Transfer Objects). It ensures that any service implementing this interface can handle data retrieval, creation, updating, and deletion in a standard manner.


```
CrudServiceImpl<D extends Dto, E extends Entity, ID>
```
An abstract class that implements the `CrudService` and integrates additional functionalities such as entity retrieval by ID and complex query constructions. It uses generics to handle various types of entities and their identifiers dynamically.

# Core Funcionalities

1. Data Retrieval:

- Methods like `search()`, `findById(ID id)`, and `find()` allow fetching data based on different criteria and identifiers.
- Implements permissions checking and dynamic result filtering based on execution context, ensuring that only authorized data is accessible.

2. Data Modification:

- Handles `create(List<D> dtos)`, `update(List<D> dtos)`, and `delete(List<D> dtos)` operations.
- Each operation ensures that data integrity and security policies are enforced before performing any changes.
- Utilizes transactional contexts to maintain data consistency.

3. Context-Driven Logic:

- Uses `ExecContextContainer` to adapt behavior based on runtime conditions and parameters.
- `MappingContext` setups for read and modify operations ensure that entity mapping adheres to the current context requirements.

4. Authorization:

- Integrates with an `AuthorizationService` to check permissions dynamically based on the security context and DTO identifiers.
- Throws exceptions when unauthorized actions are attempted, thus securing the data access layer.

# Service Extensions

## Country Service

The `CountryService` is a specialized implementation of the `RecycloneCrudServiceImpl`, tailored specifically for managing country data. It leverages the generic CRUD capabilities and extends them with configurations and mappings pertinent to country data management.

The primary purpose of the `CountryService` is to provide a dedicated service layer that handles operations related to country entities, such as creation, retrieval, updating, and deletion, while ensuring compliance with specific security and business rules associated with countries.

### Interface

**Description**:
- The `CountryService` interface extends the `CrudService<Country>` and specifies the security domain specific to country data management.
- It provides a framework for implementing country-specific logic and security settings.

**Methods**:
- `getSecurityDomain()` returns the domain identifier for countries, used in security operations to verify permissions.

### Implementation

**Annotations**:
- **Slf4j**: Used for logging operations within the service.
- **ApplicationScoped**: Specifies that a single instance of `CountryService` should exist per application deployment.
- **ServiceType**: Annotation indicating this service's specific implementation type, configured to use the default constants.

**Dependency Injection**:
- `CountryRepository`: Injected repository that handles the persistence operations for country entities.
- `CountryToDtoMapper` and `CountryToEntityMapper`: Injected mappers to convert between DTOs and entity objects.

## Language Service

The `LanguageService` is a specialized implementation of the `RecycloneCrudServiceImpl`, designed specifically for managing language data. It leverages the generic CRUD capabilities and extends them with configurations and mappings pertinent to language data management.

The primary purpose of the `LanguageService` is to provide a dedicated service layer that handles operations related to language entities, such as creation, retrieval, updating, and deletion, while ensuring compliance with specific security and business rules associated with languages.

### Interface

**Description**:
- The `LanguageService` interface extends the `CrudService<Language>` and specifies the security domain specific to language data management.
- It provides a framework for implementing country-specific logic and security settings.

**Methods**:
- `getSecurityDomain()` returns the domain identifier for countries, used in security operations to verify permissions.

### Implementation

**Annotations**:
- **Slf4j**: Used for logging operations within the service.
- **ApplicationScoped**: Specifies that a single instance of `LanguageService` should exist per application deployment.
- **ServiceType**: Annotation indicating this service's specific implementation type, configured to use the default constants.

**Dependency Injection**:
- `LanguageRepository`: Injected repository that handles the persistence operations for country entities.
- `LanguageToDtoMapper` and `LanguageToEntityMapper`: Injected mappers to convert between DTOs and entity objects.

## Tag Service

### Interface

**Description**:
- Extends the `CrudService<Tag>`, defining the basic CRUD operations tailored for tag entities.
- Specifies the security domain specific to tagging, ensuring operations comply with security protocols.

**Methods**:
- `getSecurityDomain()`: Returns the security domain for tags, crucial for validating permissions associated with tagging operations.

### Implementation

**Annotations**:
- **Slf4j**: Utilized for logging, providing insights into service operations and aiding in troubleshooting.
- **ApplicationScoped**: Indicates that a single instance of the service should be maintained throughout the application’s lifecycle.
- **ServiceType**: Specifies the service's implementation type, set to use the default constants.

**Dependency Injection**:
- `TagRepository`: The repository responsible for handling the persistence operations for tag entities.
- `TagToDtoMapper` and `TagToEntityMapper`: Responsible for converting tag entities to and from DTOs.
- `MapperSubTypeConfig`: Injected to manage subtype configurations within mapping contexts, especially useful for handling polymorphic entity structures in tagging.