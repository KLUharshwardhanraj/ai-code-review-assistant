# AI Code Review Assistant

**An AI-powered code review platform built with Java, Spring Boot, React.js, and Google Gemini API.**

AI Code Review Assistant automates code analysis by identifying potential bugs, code antipatterns, security vulnerabilities, and performance issues. It leverages Google's Gemini API to generate structured review findings and actionable optimization recommendations.

Beyond AI-powered analysis, the application incorporates enterprise-oriented backend engineering practices, including fault tolerance, centralized logging, application monitoring, REST API documentation, and database persistence.

---

## Key Features

- **AI-Powered Code Analysis:** Integrates Google Gemini API to analyze Java, Python, JavaScript, and other code snippets, identifying potential issues and suggesting improvements.
- **Structured Review Findings:** Organizes analysis results into actionable categories such as bugs, warnings, and improvements.
- **Human-in-the-Loop Review:** Allows developers to accept or reject individual AI-generated suggestions and track review progress through acceptance counters.
- **Resilient API Integration:** Implements Spring Retry to handle transient failures during external API communication.
- **Centralized Logging & Metrics:** Uses Spring AOP to separate cross-cutting concerns and capture execution metrics.
- **Application Monitoring:** Integrates Spring Boot Actuator and Micrometer Prometheus for health checks and application performance monitoring.
- **Interactive API Documentation:** Provides Swagger UI through Springdoc OpenAPI for exploring and testing REST endpoints.
- **Dual Database Support:** Uses H2 for out-of-the-box local development and MySQL for persistent storage.

## Technology Stack

| Category | Technologies |
|---|---|
| Language | Java 17 |
| Backend Framework | Spring Boot 3.4.1 |
| Frontend | React.js |
| UI & Styling | CSS |
| AI Integration | Google Gemini API |
| ORM & Persistence | Spring Data JPA, Hibernate |
| Databases | H2, MySQL |
| Fault Tolerance | Spring Retry |
| Cross-Cutting Concerns | Spring AOP |
| Monitoring | Spring Boot Actuator |
| Metrics | Micrometer, Prometheus |
| API Documentation | Springdoc OpenAPI, Swagger UI |
| Build Tool | Maven |
| Testing & Coverage | JUnit, JaCoCo |
| Development Tools | Git, GitHub, npm |

---

## Architecture & Project Structure

The application follows a layered backend architecture to maintain separation of concerns, improve maintainability, and simplify future enhancements.

```text
ai-code-review-assistant/
│
├── src/
│   └── main/
│       ├── java/com/example/aicodereview/
│       │   ├── controller/
│       │   │   └── REST API endpoints
│       │   │
│       │   ├── service/
│       │   │   └── Business logic and Gemini API integration
│       │   │
│       │   ├── repository/
│       │   │   └── Spring Data JPA repositories
│       │   │
│       │   ├── aspect/
│       │   │   └── Centralized logging and metrics
│       │   │
│       │   └── config/
│       │       └── Application and API configurations
│       │
│       └── resources/
│           └── application.yml
│
├── frontend/
│   └── React application
│
├── pom.xml
├── mvnw
├── mvnw.cmd
└── README.md
```

---

## Complete Setup & Run Guide

Follow the steps below to clone, configure, and run the application locally on Windows, macOS, or Linux.

### 1. Prerequisites

Install the following tools before proceeding:

| Requirement | Version | Verification |
|---|---|---|
| Java JDK | 17 or higher | `java -version` |
| Node.js | v18 or higher | `node -v` |
| npm | Included with Node.js | `npm -v` |
| Git | Latest stable version | `git --version` |
| Google Gemini API Key | Required | Google AI Studio |
| MySQL | 8+ (Optional) | `mysql --version` |

**Database Configuration:** H2 is preconfigured by default, allowing the application to run without installing MySQL.

Generate your Gemini API key through [Google AI Studio](https://aistudio.google.com/).

### 2. Clone the Repository

Open your terminal and execute:

```bash
git clone https://github.com/KLUharshwardhanraj/ai-code-review-assistant.git

cd ai-code-review-assistant
```

### 3. Configure Environment Variables

The application requires a Google Gemini API key to perform AI-powered code analysis.

Set the `GEMINI_API_KEY` environment variable in the terminal session used to start the backend.

**Windows PowerShell**

```powershell
$env:GEMINI_API_KEY="your_actual_gemini_api_key"
```

**Windows Command Prompt**

```cmd
set GEMINI_API_KEY=your_actual_gemini_api_key
```

**macOS / Linux (Bash / Zsh)**

```bash
export GEMINI_API_KEY="your_actual_gemini_api_key"
```

#### Optional: Configure MySQL

By default, the application uses an in-memory H2 database.

To switch to MySQL:

1. Install and start MySQL.
2. Create a database named `aicodereview`.
3. Configure the following environment variables.

**Windows PowerShell**

```powershell
$env:SPRING_DATASOURCE_URL="jdbc:mysql://localhost:3306/aicodereview"
$env:SPRING_DATASOURCE_USERNAME="root"
$env:SPRING_DATASOURCE_PASSWORD="your_mysql_password"
```

For macOS and Linux, use the equivalent `export` commands.

Keep API keys and database credentials private. Never commit actual credentials to GitHub.

### 4. Build and Run the Backend

The project includes the Maven Wrapper, so a separate Maven installation is not required.

**Windows**

```powershell
.\mvnw clean spring-boot:run
```

**macOS / Linux**

```bash
chmod +x mvnw
./mvnw clean spring-boot:run
```

Wait until the application starts successfully. You should see a log message similar to:

```text
Started AiCodeReviewApplication
```

#### Verify Backend Health

Open a new terminal or browser and execute:

```bash
curl http://localhost:8080/actuator/health
```

Expected response:

```json
{
  "status": "UP"
}
```

### 5. Run the React Frontend

Keep the backend running and open a second terminal window.

Navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Once Vite starts successfully, open the local URL displayed in the terminal. The default address is:

```text
http://localhost:5173
```

### 6. Verify Application Functionality

After starting both services, perform the following end-to-end checks:

**Step 1: Submit Code**

Open the application dashboard, enter a Java, Python, or JavaScript code snippet, and click **Review Code**.

**Step 2: Review AI Findings**

Wait for the Gemini API to analyze the submitted code. Review the generated findings, including bugs, warnings, and suggested improvements.

**Step 3: Evaluate Suggestions**

Use the Accept Suggestion or Reject actions to evaluate individual findings.

**Step 4: Track Review Progress**

Verify that the review progress bar and acceptance counters update based on your decisions.

### 7. API Documentation & Monitoring

The application exposes interactive API documentation and monitoring endpoints.

| Service | Endpoint |
|---|---|
| Swagger UI | `http://localhost:8080/swagger-ui/index.html` |
| Application Health | `http://localhost:8080/actuator/health` |
| Application Metrics | `http://localhost:8080/actuator/metrics` |
| Prometheus Metrics | `http://localhost:8080/actuator/prometheus` |

These endpoints help developers inspect REST APIs, monitor application health, and access operational metrics.

### 8. Run Automated Tests & Generate Coverage

Execute the following command to run the automated test suite and generate the JaCoCo coverage report.

**Windows**

```powershell
.\mvnw clean test
```

**macOS / Linux**

```bash
./mvnw clean test
```

After successful execution, open the generated HTML coverage report:

```text
target/site/jacoco/index.html
```

The report provides visibility into code coverage across the tested application components.

---

## Troubleshooting

| Issue | Possible Solution |
|---|---|
| Gemini API unavailable or rate-limited | Verify your API key and check your Gemini API quota and rate limits. Restart the backend after configuring the key. |
| Port 8080 already in use | Stop the process occupying port 8080 or configure a different server port. |
| Frontend CORS error | Verify that the frontend origin matches the backend's allowed CORS configuration. |
| MySQL connection failure | Verify MySQL is running and check the database name, username, password, and connection URL. |
| Frontend dependencies missing | Run `npm install` from the frontend directory. |
| Backend fails to start | Verify Java 17+ is installed and inspect the Maven startup logs. |

To run the backend on a different port:

```bash
./mvnw spring-boot:run -Dspring-boot.run.arguments="--server.port=8081"
```

---

## Engineering Highlights

This project demonstrates practical implementation of several backend engineering concepts:

- **Layered Architecture:** Separation of controller, service, repository, and configuration responsibilities.
- **External API Integration:** Communication with Google Gemini API for AI-powered code analysis.
- **Fault Tolerance:** Retry mechanisms for handling temporary external service failures.
- **Aspect-Oriented Programming:** Centralized logging and execution metrics using Spring AOP.
- **Observability:** Health monitoring and metrics exposure through Actuator and Prometheus.
- **Database Abstraction:** Persistence management using Spring Data JPA with H2 and MySQL support.
- **Automated Testing:** JUnit-based testing and JaCoCo code coverage reporting.
- **API Design:** RESTful endpoints documented using OpenAPI and Swagger UI.

---

## Future Enhancements

- Support for additional programming languages and code analysis rules.
- Integration with GitHub repositories and pull request workflows.
- Automated code quality scoring and severity-based prioritization.
- AI-assisted code refactoring and optimized code generation.
- Historical review analytics and reporting.

---

## Repository

**GitHub:** [AI Code Review Assistant](https://github.com/KLUharshwardhanraj/ai-code-review-assistant)

**Developed by:** Harshwardhan Raj

**Technologies:** Java | Spring Boot | React.js | MySQL | Google Gemini API

