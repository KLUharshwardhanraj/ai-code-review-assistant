# AI Code Review Assistant

An AI-powered code review application designed to automate code analysis and provide intelligent code improvement recommendations. The application integrates Google's Gemini API to identify potential bugs, code antipatterns, security vulnerabilities, and performance issues while suggesting actionable optimizations.

Built using **Java 17, Spring Boot, and React.js**, the application follows a modular backend architecture with resilience mechanisms, centralized logging, monitoring, and database integration.

## Tech Stack

### Backend
- **Programming Language:** Java 17
- **Framework:** Spring Boot 3.4.1
- **Data Persistence:** Spring Data JPA, MySQL, H2 Database
- **Resilience:** Spring Retry
- **Aspect-Oriented Programming:** Spring AOP
- **Monitoring & Observability:** Spring Boot Actuator, Micrometer Prometheus
- **API Documentation:** Springdoc OpenAPI (Swagger UI)
- **Build Tool:** Maven
- **Code Coverage:** JaCoCo

### Frontend
- **Framework:** React.js
- **Styling:** CSS
- **Architecture:** Component-based UI architecture

## Key Features

### 1. AI-Powered Code Analysis
- Integrates Google's Gemini API to perform intelligent code reviews.
- Identifies potential bugs, code antipatterns, and security vulnerabilities.
- Provides actionable suggestions for improving code quality and performance.

### 2. Resilient Backend Architecture
- Implements Spring Retry to handle transient failures during external API communication.
- Uses Spring AOP to centralize logging and execution metrics.
- Promotes separation of concerns and maintainable business logic.

### 3. Application Monitoring & Observability
- Integrates Spring Boot Actuator for application health monitoring.
- Uses Micrometer Prometheus to expose application metrics.
- Provides visibility into application health and performance.

### 4. REST API Documentation
- Documents REST API endpoints using Springdoc OpenAPI.
- Provides an interactive Swagger UI for exploring and testing API endpoints.
- Accessible through `/swagger-ui.html`.

### 5. Dual Database Configuration
- Uses MySQL for persistent data storage.
- Supports H2 Database for lightweight local development and testing.
- Leverages Spring Data JPA for database operations and persistence management.

## Project Structure

```text
ai-code-review-assistant/
│
├── src/
│   └── main/
│       ├── java/com/example/aicodereview/
│       │   ├── controller/       # REST API endpoints
│       │   ├── service/          # Business logic and Gemini API integration
│       │   ├── repository/       # Spring Data JPA repositories
│       │   ├── aspect/           # AOP-based logging and metrics
│       │   └── config/           # Application and API configurations
│       │
│       └── resources/
│           └── application.yml   # Application configuration
│
├── pom.xml                       # Maven dependencies and build configuration
└── README.md
```

## Getting Started

Follow these instructions to set up and run the application locally.

### Prerequisites

Ensure the following tools are installed on your system:

- Java 17 or later
- Node.js and npm
- Apache Maven
- MySQL (if using MySQL configuration)
- Google Gemini API Key

### 1. Clone the Repository

```bash
git clone https://github.com/KLUharshwardhanraj/ai-code-review-assistant.git

cd ai-code-review-assistant
```

### 2. Configure Environment Variables

Configure your Gemini API key and database credentials in the application configuration.

Avoid committing API keys, passwords, or other sensitive credentials to version control.

### 3. Run the Backend

```bash
mvn clean install

mvn spring-boot:run
```

### 4. Run the Frontend

Navigate to the frontend directory and execute:

```bash
npm install

npm start
```

### 5. Access API Documentation

Once the backend is running, access the interactive Swagger UI:

```text
http://localhost:8080/swagger-ui.html
```

## Monitoring

The application exposes monitoring and metrics endpoints through Spring Boot Actuator and Micrometer.

```text
/actuator/health
/actuator/metrics
/actuator/prometheus
```

## Repository

**GitHub:** https://github.com/KLUharshwardhanraj/ai-code-review-assistant

---

*Developed using Java, Spring Boot, React.js, and Google Gemini API.*
