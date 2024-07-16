# Resources

## Country Resource

### Package Structure

**Interface**: `com.dropchop.recyclone.rest.jaxrs.api.localization.CountryResource`

**Implementation**: `com.dropchop.recyclone.rest.jaxrs.server.localization.CountryResource`

### API Endpoint

`/public/localization/country`

This is the entry point for interacting with country data. It provides methods to get all countries, fetch specific countries by their codes, and search countries based on given parameters.

### Operations

**Get All Countries**
- HTTP Method: GET
- Endpoint: /
- Produces: application/json
- Description: Retrieves a list of all countries.
- Permissions: Requires permission to view country data. 

**Implementation Details**: The `get()` method in the implementation class uses the `CountryService` to fetch all country data available in the system. It leverages the service layer's search functionality without specific parameters to return all entries.

**Get Country by Code**
- HTTP Method: GET
- Endpoint: `/{code}`
- Path Parameter: code - a two-letter country code.
- Regex: `[a-z]{2}(([\\-\\w])*(%2A)*)*`
- Produces: application/json
- Description: Fetches a country based on its two-letter code. The regex allows for URL-encoded characters and complex patterns if necessary.
- Permissions: Requires permission to view country data.

**Implementation Details**: `getByCode(String code)` method performs validation to ensure the provided parameters are of the correct type (CodeParams). If validation fails, it throws a `ServiceException`. Once validated, it sets the code in the parameters and uses `CountryService` to perform a search.

**Search Countries**
- HTTP Method: POST
- Endpoint: `/search`
- Consumes: application/json
- Produces: application/json
- Description: Searches countries based on parameters encapsulated in CodeParams, which might include codes, names, or other criteria.
- Permissions: Requires permission to perform country data search operations.

**Implementation Details**: The search(CodeParams parameters) method directly utilizes the CountryService with the provided search parameters to return filtered results.

### Utility Methods

**Unwrapping Results**:
- **Method**: `default List<Country> unwrap(Result<Country> result)`
- **Description**: Utility method used in default implementations in the interface to extract a list of country objects from a Result<Country> wrapper.

## Language Resource

### Package Structure

**Interface**: `com.dropchop.recyclone.rest.jaxrs.api.localization.LanguageResource`

**Implementation**: `com.dropchop.recyclone.rest.jaxrs.server.localization.LanguageResource`

### API Endpoint

`/public/localization/language`

This URL is the primary entry point for interactions concerning language data, providing methods to retrieve, search, and manage language entries based on specified parameters.

### Operations

**Get All Languages**
- HTTP Method: GET
- Endpoint: /
- Produces: application/json
- Description: Retrieves a list of all available languages.
- Permissions: Requires permission to view language data.

**Implementation Details**: The `get()` method uses the `LanguageService` to fetch all language data from the system. It leverages the generalized search functionality provided by the service layer, without specific parameters, to return all language entries.

**Get Language by Code**
- HTTP Method: GET
- Endpoint: `/{code}`
- Path Parameter: code - a code representing the language (typically ISO language codes).
- Regex:` [a-z]{2}(([\\-\\w])*(%2A)*)*`
- Produces: application/json
- Description: Fetches a specific language by its unique code. The regex ensures the code conforms to expected patterns, accommodating potentially complex code structures.
- Permissions: Requires permission to view specific language data.

**Implementation Details**: `getByCode(String code)` method first checks if the parameters are of type `CodeParams`. If not, it throws a `ServiceException`. After validation, the code is set within the parameters, and `LanguageService` is then used to search for and return the relevant language data.

**Search Languages**
- HTTP Method: POST
- Endpoint: `/search`
- Consumes: application/json
- Produces: application/json
- Description: Allows for searching languages based on detailed criteria encapsulated within CodeParams, which might include language codes, names, or other attributes.
- Permissions: Requires permission to execute search operations on language data.

**Implementation Details**: The `search(CodeParams parameters)` method utilizes `LanguageService` with the provided parameters to perform a targeted search and return the results that match the specified criteria.

### Utility Methods

**Unwrapping Results**:
- **Method**: `default List<Language> unwrap(Result<Language> result)`
- **Description**: A utility method within the interface that simplifies extracting language data from the `Result<Language>` wrapper, primarily used in default methods to streamline the return of plain lists from the wrapped results.

## Tag Resource

### Package Structure

**Interface**: `com.dropchop.recyclone.rest.jaxrs.api.tagging.TagResource`

**Implementation**: `com.dropchop.recyclone.rest.jaxrs.server.tagging.TagResource`

### API Endpoint

`/public/tagging/tag`

This endpoint serves as the primary interface for operations related to tag management, including retrieval and manipulation of tag data.

### Operations

**Get All Tags**

- HTTP Method: GET
- Endpoint: /
- Produces: application/json
- Description: Retrieves a list of all tags currently available in the system.
- Permissions: Requires the viewer's permission to access tag data.

**Implementation Details**: The `get()` method in the server-side implementation uses the `TagService` to fetch all tags. It utilizes the service's search functionality without specific parameters to return a comprehensive list of tags.

**Get Tag by ID**

- HTTP Method: GET
- Endpoint: `/{id}`
- Path Parameter: id - UUID of the tag.
- Regex: UUID validation pattern.
- Produces: application/json
- Description: Fetches a specific tag by its UUID.
- Permissions: Requires permission to view individual tag data.

**Implementation Details**: `getById(UUID id)` method ensures the parameters are of type `TagParams`. If not, it throws a `ServiceException`. After validation, the UUID is set within the parameters, and `TagService` is then utilized to search for and return the relevant tag data.

**Get Tags by Type**

- HTTP Method: GET
- Endpoint: `/{type}`
- Path Parameter: type - a string representing the tag type.
- Regex: Ensures the type string starts with an uppercase letter followed by alphanumeric characters.
- Produces: application/json
- Description: Retrieves tags filtered by their type.
- Permissions: Requires permission to view tags based on their type.

**Implementation Details**: `getByType(String type)` method performs parameter validation to check for `TagParams`. It sets the type in the parameters and uses `TagService` to perform a search based on the specified type.

**Search Tags**

- HTTP Method: POST
- Endpoint: `/search`
- Consumes: application/json
- Produces: application/json
- Description: Allows searching tags based on detailed criteria provided through TagParams.
- Permissions: Requires permission to perform search operations on tag data.

**Implementation Details**: The `search(TagParams params)` method leverages `TagService` with the provided search parameters to conduct a targeted search and return results matching the specified criteria.

### Utility Methods

**Unwrapping Results**:
- **Method**: `default List<T> unwrap(Result<T> result)`
- **Description**: A utility method used in the interface's default implementations to extract a list of tags from a Result<T> wrapper, simplifying the return of lists from complex result objects.