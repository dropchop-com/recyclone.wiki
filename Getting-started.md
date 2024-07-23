
## Prerequisites

Before you begin, ensure you have the following installed on your machine:

- **Java JDK 17**: Recyclone is built with Java 17, so you will need this version or later installed to compile and run the project.
- **Maven**: This project uses Maven for dependency management and build processes.
- **Git**: For version control, you’ll need Git to clone the project repository.
- **Quarkus CLI**: Useful for running and managing Quarkus applications.

## 1. Clone the repository

First, clone the Recyclone repository from GitHub to your local machine:

```
git clone https://github.com/dropchop-com/recyclone.git
cd recyclone
```

## 2. Compile the project

To ensure that all dependencies are downloaded and the project is correctly compiled, run the following Maven command in the root directory of the project:

```
mvn clean install
```

This command performs the following:

- **clean**: Removes any files from previous builds.
- **install**: Compiles the project files, packages them into a deployable artifact (JAR, WAR, etc.), and installs them into your local Maven repository.

If you dont want the tests to run during compiling, the alternative command is:

```
mvn -DskipTests=true clean install
```

## 3. Start the Development Environment

After compiling the project, navigate to the `server/quarkus/integration-tests` directory:

```
cd server/quarkus/integration-tests
```

To start the Quarkus development mode, which includes a live coding feature, run the following command:

```
quarkus dev
```

The Quarkus developer console provides a web interface for managing the development server. It allows you to see the status of your application, inspect the configuration, and more.

When running in development mode (`quarkus:dev`), Quarkus automatically enables the developer console.

Access the developer console through your browser at http://localhost:8080/q/dev.

Access the API endpoint documentation (SwaggerUI) through your browser at http://localhost:8080/api/spec/ui/.