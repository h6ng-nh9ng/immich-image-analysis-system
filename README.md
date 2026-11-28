
# Immich Image Analysis System

A microservice-based image analysis and management system integrated with Immich.

The system extends Immich with automated OCR text extraction, image integrity verification, analysis orchestration, and report generation.

## 1. Project Overview

This project integrates three independent microservices with Immich to automate image analysis and provide additional image management capabilities.

The system uses the Immich Asset ID as the primary reference to link analysis results to the original image.

## 2. Main Features

- Integration with Immich REST API
- Image metadata and asset retrieval
- OCR text extraction from images
- SHA-256 image integrity verification
- Image analysis result management
- Centralized reporting
- CSV and JSON report export
- Asset ID-based result tracking
- Docker-based deployment

## 3. System Architecture

The system consists of three microservices:

### Integration Service

- Technology: Java, Spring Boot
- Communicates with Immich REST API
- Retrieves asset metadata and image content
- Orchestrates OCR and integrity verification
- Links results using Immich Asset ID

### OCR Service

- Technology: Python, FastAPI
- Extracts text from images
- Returns recognized text and OCR metadata
- Supports image-based text analysis

### Integrity & Report Service

- Technology: C#, ASP.NET Core
- Calculates SHA-256 hashes
- Performs integrity verification
- Stores analysis results
- Aggregates data and generates reports

## 4. Technology Stack

| Component | Technology |
|---|---|
| Image management | Immich |
| Integration Service | Java, Spring Boot |
| OCR Service | Python, FastAPI |
| Integrity & Report Service | C#, ASP.NET Core |
| Database | PostgreSQL |
| Containerization | Docker, Docker Compose |
| API communication | REST, HTTP/JSON |
| Version control | Git, GitHub |

## 5. Processing Workflow

1. User uploads an image to Immich.
2. Integration Service retrieves the asset information using Immich API.
3. Integration Service obtains the image content and metadata.
4. Integration Service sends the image to OCR Service.
5. OCR Service extracts text and returns the result.
6. Integration Service sends the image or image data to Integrity & Report Service.
7. Integrity & Report Service calculates SHA-256 and performs integrity verification.
8. Analysis results are stored and linked to the Immich Asset ID.
9. Report Service aggregates results and generates reports.
10. Users can view or export analysis reports.

## 6. Repository Structure

```text
immich-image-analysis-system/
├── integration-service/
├── ocr-service/
├── integrity-report-service/
├── docs/
├── scripts/
├── .github/
│   └── workflows/
├── .gitignore
└── README.md
```

## 7. Development Environment

- Windows 11
- Docker Desktop
- Java JDK 26
- Apache NetBeans 31
- Python 3.12
- .NET 10
- Visual Studio 2026 Community
- Visual Studio Code
- Git

## 8. Project Status

### Environment Setup

- [x] Development environment setup
- [x] Project directory creation
- [x] Git initialization
- [x] GitHub repository creation
- [x] Initial commit and remote setup

### Development

- [ ] System architecture documentation
- [ ] Immich integration
- [ ] Integration Service
- [ ] OCR Service
- [ ] Integrity & Report Service
- [ ] Database integration
- [ ] Docker Compose deployment
- [ ] Testing
- [ ] Documentation

## 9. Documentation

Project documentation is located in the `docs/` directory.

- Architecture
- Workflow
- API Design
- Development Plan

## 10. Disclaimer

This project is developed for educational and research purposes.

The system is designed to integrate with Immich through its public API. It does not intend to replace Immich's core functionality or directly modify its internal database.
