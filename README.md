## 1. Problem Statement Overview

This project is a minimal Java application built with Maven to demonstrate a basic software build and execution flow. The goal is to provide a simple example that can be compiled, packaged, and run in a standard Java environment, including CI/CD workflows such as Jenkins.

The application serves as a starting point for learning:
- Java project structure
- Maven-based build configuration
- Java class entry point execution
- Basic automation in DevOps pipelines

---

## 2. Solution Approach

The solution uses a lightweight Maven project structure with a single Java class named `com.example.App`. Maven handles dependency management and packaging, while the application itself prints a simple message to the console.

The project follows a standard Java layout:
- Source code is stored under `src/main/java`
- Build metadata is defined in `pom.xml`
- The compiled artifact is produced as a runnable JAR

This approach keeps the project easy to understand, build, and extend while demonstrating the essentials of a Java application in a DevOps setup.

---

## 3. Dependencies and Setup Instructions

### Prerequisites
Before running this project, ensure the following are installed on your machine:

- Java JDK 11 or later
- Apache Maven 3.6 or later
- A terminal or command prompt

### Verify installation
Run the following commands:

```bash
java -version
mvn -version
```

### Name - Chandan S
### Assignment - Project 1.1 - Implementing Jenkins Pipeline as Code Using Jenkinsfile
