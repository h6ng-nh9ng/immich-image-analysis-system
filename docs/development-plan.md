# Development Plan — Immich Image Analysis System

## 1. Project Overview

This development plan defines the implementation sequence, milestones, testing activities, and expected deliverables for the Immich Image Analysis System.

The project integrates three services:

1. Integration Service — Java and Spring Boot.
2. OCR Service — Python and FastAPI.
3. Integrity & Report Service — C# and ASP.NET Core.

The system integrates with Immich through its public API and uses PostgreSQL for storing analysis results.

## 2. Development Approach

The project follows an incremental development approach.

Each service is implemented and tested independently before integrating it with other services.

Development principles:

- Build one service at a time.
- Verify each milestone before proceeding.
- Use REST APIs for service communication.
- Use Immich Asset ID to correlate processing results.
- Use Docker Compose to manage the application environment.
- Store configuration outside source code.
- Test service functionality before integration.
- Maintain documentation throughout development.

## 3. Development Environment

| Component | Technology |
|---|---|
| Operating System | Windows 11 |
| IDE | Visual Studio Code |
| Java Development | JDK 26, Spring Boot, Maven |
| OCR Development | Python 3.12, FastAPI |
| Integrity & Report Development | .NET 10, ASP.NET Core |
| Database | PostgreSQL |
| Containerization | Docker, Docker Compose |
| Version Control | Git, GitHub |
| Image Management | Immich |

## 4. Development Milestones

### Milestone 1 — Project Preparation

**Objectives**

Prepare the repository, development environment, architecture, and documentation.

**Tasks**

- [x] Create project directory structure.
- [x] Initialize Git repository.
- [x] Create GitHub repository.
- [x] Configure Git remote.
- [x] Create `.gitignore`.
- [x] Create README.
- [x] Document system architecture.
- [x] Document processing workflow.
- [x] Define initial API contracts.
- [ ] Complete development plan documentation.

**Expected result**

A structured repository and documented system design ready for implementation.

### Milestone 2 — Immich Environment

**Objectives**

Prepare a working Immich environment and verify API access.

**Tasks**

- [ ] Identify the Immich version to use.
- [ ] Deploy or prepare an Immich instance.
- [ ] Verify Immich Web interface access.
- [ ] Create or configure API credentials.
- [ ] Verify API authentication.
- [ ] Retrieve asset metadata through the API.
- [ ] Retrieve original image content through the API.
- [ ] Record the API operations and responses needed by Integration Service.

**Expected result**

Integration Service can access Immich assets through the public API.

### Milestone 3 — OCR Service

**Objectives**

Implement a standalone service for text recognition in images.

**Tasks**

- [ ] Create Python project structure.
- [ ] Create Python virtual environment.
- [ ] Install required dependencies.
- [ ] Implement FastAPI application.
- [ ] Implement health-check endpoint.
- [ ] Implement image upload endpoint.
- [ ] Integrate OCR engine.
- [ ] Extract text from uploaded images.
- [ ] Return OCR results in JSON.
- [ ] Implement error handling.
- [ ] Test OCR with different image types.
- [ ] Create Dockerfile.
- [ ] Verify service operation inside Docker.

**Expected result**

OCR Service can receive an image, recognize text, and return the result through its API.

### Milestone 4 — Integrity & Report Service

**Objectives**

Implement image integrity verification, database storage, and report generation.

**Tasks**

- [ ] Create ASP.NET Core Web API project.
- [ ] Configure application settings.
- [ ] Configure PostgreSQL connection.
- [ ] Define database entities.
- [ ] Implement database migration.
- [ ] Implement health-check endpoint.
- [ ] Implement image upload and analysis-result endpoint.
- [ ] Calculate SHA-256 hashes.
- [ ] Implement baseline hash creation.
- [ ] Implement subsequent integrity comparison.
- [ ] Store OCR results.
- [ ] Store integrity results.
- [ ] Store processing statuses and timestamps.
- [ ] Implement retrieval by Immich Asset ID.
- [ ] Implement analysis-result listing.
- [ ] Implement JSON report export.
- [ ] Implement CSV report export.
- [ ] Implement error handling.
- [ ] Create Dockerfile.
- [ ] Test service independently.

**Expected result**

Integrity & Report Service can calculate and verify image hashes, store analysis data, retrieve results, and export reports.

### Milestone 5 — Integration Service

**Objectives**

Implement the main service that connects Immich, OCR Service, and Integrity & Report Service.

**Tasks**

- [ ] Create Spring Boot project.
- [ ] Configure Maven dependencies.
- [ ] Configure application settings.
- [ ] Implement health-check endpoint.
- [ ] Implement Immich API client.
- [ ] Retrieve asset metadata.
- [ ] Retrieve image content.
- [ ] Implement asset-analysis endpoint.
- [ ] Implement OCR Service client.
- [ ] Implement Integrity & Report Service client.
- [ ] Implement the analysis workflow.
- [ ] Implement status tracking.
- [ ] Implement error handling.
- [ ] Implement timeout handling.
- [ ] Implement retry rules for temporary failures.
- [ ] Implement duplicate-request protection.
- [ ] Test Integration Service independently.

**Expected result**

Integration Service can retrieve an image from Immich and coordinate OCR and integrity processing.

### Milestone 6 — Service Integration

**Objectives**

Connect all services and verify the complete processing workflow.

**Tasks**

- [ ] Configure service URLs.
- [ ] Configure Docker networking.
- [ ] Configure PostgreSQL.
- [ ] Connect Integration Service to OCR Service.
- [ ] Connect Integration Service to Integrity & Report Service.
- [ ] Verify Immich API integration.
- [ ] Verify Asset ID correlation.
- [ ] Verify result persistence.
- [ ] Verify overall status handling.
- [ ] Verify partial-success scenarios.
- [ ] Verify retry behavior.
- [ ] Verify duplicate-processing protection.

**Expected result**

The complete system operates as an integrated application.

### Milestone 7 — Docker Compose Deployment

**Objectives**

Run the application components in a unified container environment.

**Tasks**

- [ ] Create Dockerfile for Integration Service.
- [ ] Create Dockerfile for OCR Service.
- [ ] Create Dockerfile for Integrity & Report Service.
- [ ] Configure PostgreSQL container.
- [ ] Create Docker Compose configuration.
- [ ] Configure environment variables.
- [ ] Configure internal service networking.
- [ ] Configure persistent database storage.
- [ ] Start services through Docker Compose.
- [ ] Verify container health.
- [ ] Verify service-to-service communication.
- [ ] Verify restart behavior.

**Expected result**

The application can be started and managed using Docker Compose.

### Milestone 8 — System Testing

**Objectives**

Validate the system against functional requirements.

**Test scenarios**

1. Analyze an image containing readable text.
2. Analyze an image without text.
3. Analyze an unsupported image.
4. Analyze an image with OCR failure.
5. Analyze an image with integrity-processing failure.
6. Verify the first hash establishes a baseline.
7. Verify an unchanged image produces a matching hash.
8. Verify a modified image produces a different hash.
9. Retrieve analysis results using Asset ID.
10. Export analysis results as JSON.
11. Export analysis results as CSV.
12. Verify duplicate processing behavior.
13. Verify service failure handling.
14. Verify database persistence after service restart.

**Expected result**

The system meets the required functional behavior and handles expected failures correctly.

### Milestone 9 — Documentation and Finalization

**Objectives**

Prepare the project for demonstration and submission.

**Tasks**

- [ ] Complete README.
- [ ] Complete architecture documentation.
- [ ] Complete workflow documentation.
- [ ] Complete API documentation.
- [ ] Complete installation instructions.
- [ ] Complete deployment instructions.
- [ ] Complete testing documentation.
- [ ] Capture application screenshots.
- [ ] Record test results.
- [ ] Prepare demonstration workflow.
- [ ] Review source code.
- [ ] Verify Git repository.
- [ ] Commit and push final implementation.

**Expected result**

A complete project repository with implementation, documentation, test evidence, and deployment instructions.

## 5. Implementation Order

The recommended implementation order is:

1. Prepare Immich and verify API access.
2. Develop OCR Service independently.
3. Develop Integrity & Report Service independently.
4. Develop Integration Service.
5. Integrate the three services.
6. Containerize the services.
7. Deploy using Docker Compose.
8. Perform system testing.
9. Complete documentation and demonstration.

## 6. Testing Strategy

### 6.1 Unit Testing

Test individual functions and components:

- Image validation.
- OCR processing.
- SHA-256 calculation.
- Hash comparison.
- Status calculation.
- Result formatting.

### 6.2 API Testing

Test service endpoints:

- Health checks.
- Image uploads.
- OCR requests.
- Integrity requests.
- Result retrieval.
- Report exports.

### 6.3 Integration Testing

Test communication between:

- Integration Service and Immich.
- Integration Service and OCR Service.
- Integration Service and Integrity & Report Service.
- Integrity & Report Service and PostgreSQL.

### 6.4 End-to-End Testing

Test the entire workflow:

Immich asset → Integration Service → OCR Service → Integrity & Report Service → PostgreSQL → Result retrieval and report export.

## 7. Project Completion Criteria

The project is considered complete when:

- [ ] All three services have been implemented.
- [ ] Integration Service communicates with Immich.
- [ ] OCR Service recognizes image text.
- [ ] Integrity Service calculates SHA-256 hashes.
- [ ] Integrity verification compares hashes with a stored baseline.
- [ ] Analysis results are stored in PostgreSQL.
- [ ] Results are correlated using Immich Asset ID.
- [ ] Processing statuses are tracked.
- [ ] The system supports partial completion.
- [ ] Results can be retrieved through APIs.
- [ ] Reports can be exported as JSON and CSV.
- [ ] All services run through Docker Compose.
- [ ] Functional testing has been completed.
- [ ] Documentation is available in the GitHub repository.

## 8. Risks and Mitigation

| Risk | Mitigation |
|---|---|
| Immich API changes | Verify API against the deployed version |
| OCR accuracy varies | Test different image types and resolutions |
| Service communication failures | Implement timeout and retry handling |
| Duplicate analysis | Use Asset ID and idempotency checks |
| Image modification detection | Compare current hash with stored baseline |
| Database unavailable | Handle persistence errors and service health |
| Container startup issues | Configure service dependencies and health checks |
| Large image files | Validate file size and manage processing resources |

## 9. Future Improvements

- Automatic asset discovery.
- Event-driven image processing.
- Background job processing.
- Message queue integration.
- Web dashboard.
- Advanced report filters.
- Image classification.
- Object detection.
- OCR language configuration.
- Monitoring and metrics.
- Authentication and authorization.
- Distributed processing.

## 10. Current Progress

| Phase | Status |
| Project structure | Completed |
| Git and GitHub setup | Completed |
| README | Created |
| Architecture documentation | Created |
| Workflow documentation | Created |
| API design | Created |
| Development plan | In progress |
| Immich environment | Not started |
| OCR Service | Not started |
| Integrity & Report Service | Not started |
| Integration Service | Not started |
| Service integration | Not started |
| Docker Compose deployment | Not started |
| System testing | Not started |

The implementation will proceed milestone by milestone, validating each stage before moving to the next.