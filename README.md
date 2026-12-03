# First Java Spring Application

A simple Spring Boot web application that uses Thymeleaf to render an HTML greeting page. The page accepts a name through a query parameter and displays a random cat image.

## Features

- Spring Boot application built with Java 17
- Thymeleaf server-side templates
- Custom greeting text through the `/greeting` endpoint
- Static cat image served by Spring MVC
- Maven wrapper included for cross-platform builds

## Technology Stack

- Java 17
- Spring Boot 4.2.0
- Spring MVC
- Thymeleaf
- Maven
- JUnit 5
- Lombok

## Getting Started

### Prerequisites

- Java 17 or newer
- No separate Maven installation is required

### Run the application

On Windows:

```powershell
.\mvnw.cmd spring-boot:run
```

On macOS or Linux:

```bash
./mvnw spring-boot:run
```

The application starts on `http://localhost:8080` by default.

## Usage

Open the greeting page:

```text
http://localhost:8080/greeting
```

It displays `Hello World!` because `World` is the default name.

To provide a custom name:

```text
http://localhost:8080/greeting?name=Alex
```

The page then displays `Hello Alex!`.

![Random cat](docs/images/pic1.png)

## Project Structure

```text
src/
├── main/
│   ├── java/org/example/firstjavaspringapplication/
│   │   ├── FirstJavaSpringApplication.java
│   │   └── controller/
│   │       └── HelloController.java
│   └── resources/
│       ├── application.properties
│       ├── static/images/
│       │   └── randomcat.jpg
│       └── templates/
│           └── greeting.html
└── test/
    └── java/org/example/firstjavaspringapplication/
        └── FirstJavaSpringApplicationTests.java
```

## Build and Test

Run the test suite:

```powershell
.\mvnw.cmd test
```

Create an executable JAR:

```powershell
.\mvnw.cmd clean package
```

The generated JAR is available in the `target` directory and can be run with:

```powershell
java -jar target\FirstJavaSpringApplication-0.0.1-SNAPSHOT.jar
```
