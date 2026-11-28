
# System Architecture

## 1. Overview

The Immich Image Analysis System is an external microservice-based system
integrated with Immich through its public REST API.

The system provides OCR text extraction, image integrity verification,
analysis result management, and report generation.

The original images remain managed by Immich. The analysis system stores
processing results and references the original assets through Immich Asset IDs.

## 2. Architecture Principles

- Microservice-based architecture
- Independent service responsibilities
- REST API communication
- Docker-based deployment
- Immich API integration
- Asset ID-based result association
- Separation of image storage and analysis data
- Environment-based configuration
- Retry and error handling
- Idempotent processing where possible

## 3. System Components

### 3.1 Immich

Responsibilities:

- Image and video management
- Asset storage
- Image metadata management
- User authentication and access control
- Providing asset information through its API

Immich remains the primary image management platform.

### 3.2 Integration Service

Technology:

- Java
- Spring Boot

Responsibilities:

- Connect to Immich REST API
- Retrieve asset information
- Retrieve image content
- Track Immich Asset IDs
- Coordinate analysis requests
- Send images to OCR Service
- Send integrity requests to Integrity & Report Service
- Collect service responses
- Handle processing status
- Coordinate retries and error handling

### 3.3 OCR Service

Technology:

- Python
- FastAPI
- OCR engine

Responsibilities:

- Receive image analysis requests
- Preprocess images if necessary
- Extract text from images
- Return recognized text
- Return OCR-related metadata
- Report processing errors

### 3.4 Integrity & Report Service

Technology:

- C#
- ASP.NET Core

Responsibilities:

- Receive image data or integrity requests
- Calculate SHA-256 hash
- Record integrity information
- Verify image integrity against previously recorded hashes
- Store analysis results
- Aggregate results
- Generate reports
- Export reports in supported formats

### 3.5 PostgreSQL

Responsibilities:

- Store analysis records
- Store OCR text
- Store SHA-256 values
- Store integrity verification results
- Store processing status
- Store report metadata
- Link records using Immich Asset ID

## 4. Logical Architecture

```mermaid
flowchart TD
    U[User] --> I[Immich]

    I -->|Immich REST API| INT[Integration Service]

    INT -->|Image and OCR request| OCR[OCR Service]
    OCR -->|Recognized text| INT

    INT -->|Image and integrity request| REP[Integrity and Report Service]

    REP --> DB[(PostgreSQL)]

    INT -->|Asset ID and analysis results| REP

    REP -->|Report and status| INT
    INT -->|Analysis information| U
```

## 5. Processing Workflow

### Step 1 - Image Upload

The user uploads an image to Immich.

Immich stores and manages the original image and assigns an Asset ID.

### Step 2 - Asset Retrieval

Integration Service retrieves asset information from Immich API.

The retrieved information may include:

- Asset ID
- Filename
- MIME type
- Image dimensions
- Creation timestamp
- Other available metadata

### Step 3 - Image Retrieval

Integration Service retrieves the image content through supported Immich API endpoints.

### Step 4 - OCR Processing

Integration Service sends image content to OCR Service.

OCR Service:

- Receives the image
- Performs OCR
- Extracts recognized text
- Returns the OCR result

### Step 5 - Integrity Processing

Integration Service sends the image content and asset reference to Integrity & Report Service.

The service:

- Calculates SHA-256
- Stores the hash
- Performs integrity checks when applicable
- Records the result

### Step 6 - Result Storage

Analysis results are stored in PostgreSQL.

Each result is associated with the Immich Asset ID.

### Step 7 - Report Generation

Integrity & Report Service aggregates the analysis data.

The service generates reports and supports exporting analysis results.

## 6. Service Communication

| Source | Destination | Communication |
|---|---|---|
| Integration Service | Immich | REST API |
| Integration Service | OCR Service | HTTP REST |
| Integration Service | Integrity & Report Service | HTTP REST |
| Integrity & Report Service | PostgreSQL | Database connection |

## 7. Data Ownership

| Data | Owner |
|---|---|
| Original image | Immich |
| Image metadata | Immich |
| Asset ID | Immich |
| OCR results | Analysis system |
| SHA-256 hashes | Analysis system |
| Integrity verification records | Analysis system |
| Processing status | Analysis system |
| Analysis reports | Analysis system |

## 8. Security Considerations

- Immich API keys must not be committed to Git.
- Service configuration should use environment variables.
- Services should communicate through controlled endpoints.
- Database credentials must be stored securely.
- Image access must respect Immich permissions.
- Only required image data should be transferred between services.
- Generated reports should not expose sensitive image information unnecessarily.

## 9. Deployment Architecture

The planned deployment uses Docker Compose.

Services are deployed independently:

- Integration Service
- OCR Service
- Integrity & Report Service
- PostgreSQL

Immich may be deployed separately or accessed through an existing Immich instance.

## 10. Future Improvements

- Automatic asset detection
- Scheduled analysis
- Retry mechanisms
- Duplicate image detection
- OCR-based image search
- Analysis dashboard
- Report filtering
- Processing history
- Monitoring and logging
- Service health checks
