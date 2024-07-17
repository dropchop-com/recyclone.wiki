# Overview

Repositories in the Recyclone system play a critical role in data management by abstracting the complexities of database interactions, allowing for more modular and maintainable code. The repository interfaces define the basic to advanced CRUD operations that can be performed across various entities within the application.

# Repository Interfaces

- `Repository<E, ID>`: The root interface for all repositories, providing essential entity management functions and the ability to retrieve the Java Class type of the entity it manages.
- `ReadRepository<E, ID>`: Extends `Repository` by adding reading capabilities, such as fetching single or multiple entities by their identifiers and performing more complex queries using a RepositoryExecContext.
- `CrudRepository<E, ID>`: Extends `ReadRepository` with complete CRUD functionalities, including create, update, refresh, and delete operations for entities.

# Blaze Repository Implementation

This abstract class implements the `CrudRepository` interface using [Blaze-Persistence](https://persistence.blazebit.com/documentation.html), a rich API for JPA criteria queries, to facilitate sophisticated querying and manipulation capabilities.

## Features

- **Criteria Query Building**: Utilizes `CriteriaBuilderFactory` to construct dynamic queries based on the entity's class and context-specific requirements.
- **Custom Query Decorators**: Integrates `CriteriaDecorator` to enhance queries dynamically, such as pagination or filtering based on entity attributes.
- **Entity Lifecycle Management**: Handles entity persistence and removal directly, ensuring that entity state is appropriately managed throughout the CRUD operations.

# Functional Overview

## Data Fetching

- Entities can be retrieved by their ID using straightforward or batch methods, which are optimized by criteria queries to handle large datasets efficiently.
- Supports polymorphic queries enabling fetching of derived entity types within a single query method, enhancing flexibility.

## Data Modification

- Provides methods to save (persist) new entities or update existing ones, including batch operations which are essential for performance optimization in data-intensive applications.
- Refresh methods re-synchronize the current state of an entity with the database, useful in long transaction contexts.

## Data Deletion

- Allows deletion of entities based on their identifier, with support for batch deletions, which is crucial for maintaining data integrity and performance.

