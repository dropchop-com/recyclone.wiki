# Overview

Entities in the Recyclone system are Java Persistence API (JPA) annotated classes that represent database tables. They are designed to hold data retrieved from and persisted to a database. The provided entity classes handle localization aspects such as countries and languages, as well as a tagging system which organizes data categorically.

# Entities

## 1. ECountry

- **Description**: Represents a country with attributes such as title and language relationships. Inherits standard fields like created, modified, and deactivated timestamps to track entity lifecycle changes.


- **Associations**:
  - **Language**: Links to the `ELanguage` entity, indicating the primary language used in the country.
  - **Tags**: Uses a `ManyToMany` relationship to associate various tags, facilitating flexible categorization.

## 2. ELanguage

- **Description**: Models a language entity storing information such as language codes and associated translations. It also holds reference to a self-type for hierarchical language settings.


- **Functions**:
  - **componentsFromLocale**: Converts a `Locale` object into language attributes.
  - **Locale-Based Constructors**: Facilitate the creation of `ELanguage` instances from different locale components.

## 3. ETag

- **Description**: Acts as the base for various tagging functionalities, supporting multiple types of tags through a single table inheritance strategy.


- **Features**:
  - **Polymorphic behavior**: Supported by a discriminator column that helps in distinguishing between different tag types.
  - **Tag chaining**: Allows tags to be linked to other tags, forming a potentially hierarchical or networked structure.