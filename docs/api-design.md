# API Design — Immich Image Analysis System

## 1. Purpose

This document defines the API contracts and communication rules between the services of the Immich Image Analysis System.

The system consists of three independently developed services:

- Integration Service — Java / Spring Boot
- OCR Service — Python / FastAPI
- Integrity & Report Service — C# / ASP.NET Core

The APIs are designed to support image analysis, text recognition, integrity verification, persistent result storage, status tracking, and report generation.

## 2. API Design Principles

- RESTful API design.
- HTTP and JSON for standard request and response communication.
- Multipart/form-data for image file uploads.
- API versioning using `/api/v1`.
- Each image is identified using its Immich Asset ID.
- Services communicate through HTTP APIs.
- Service URLs and credentials are configurable through environment variables.
- Each service provides a health-check endpoint.
- Responses include status information and error messages when applicable.
- Duplicate processing requests should be handled safely.
- Internal APIs are intended for service-to-service communication.

## 3. Integration Service API

Integration Service is responsible for receiving requests, communicating with Immich, and coordinating image analysis.

### 3.1 Trigger image analysis

**Endpoint**

`POST /api/v1/assets/{assetId}/analyze`

**Purpose**

Trigger image analysis for an asset identified by its Immich Asset ID.

**Path parameter**

| Parameter | Type | Description |
|---|---|---|
| assetId | String | Unique identifier of an asset in Immich |

**Example request**

`POST /api/v1/assets/asset-12345/analyze`

**Example response**

```json
{
  "assetId": "asset-12345",
  "status": "Processing",
  "message": "Image analysis has been started."
}
```

### 3.2 Get analysis status

**Endpoint**

`GET /api/v1/assets/{assetId}/status`

**Purpose**

Retrieve the current analysis status of an asset.

**Example response**

```json
{
  "assetId": "asset-12345",
  "status": "Completed",
  "ocrStatus": "Completed",
  "integrityStatus": "Completed",
  "updatedAt": "2026-11-28T10:30:00Z"
}
```

### 3.3 Integration workflow

1. Receive an analysis request.
2. Validate the Immich Asset ID.
3. Retrieve asset information from Immich.
4. Retrieve the image content using the Immich API.
5. Send the image to OCR Service.
6. Receive OCR results.
7. Send the image and OCR results to Integrity & Report Service.
8. Receive processing and persistence results.
9. Return the overall analysis status.

## 4. OCR Service API

OCR Service is responsible for extracting text from images.

### 4.1 Health check

**Endpoint**

`GET /health`

**Purpose**

Check whether the OCR Service is operational.

**Example response**

```json
{
  "status": "healthy",
  "service": "ocr-service"
}
```

### 4.2 Recognize text from an image

**Endpoint**

`POST /api/v1/ocr`

**Content-Type**

`multipart/form-data`

**Request parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| image | File | Yes | Image file to process |
| assetId | String | No | Immich Asset ID used for correlation |

**Example response**

```json
{
  "assetId": "asset-12345",
  "status": "Completed",
  "text": "Sample text recognized from the image",
  "processingTimeMs": 850,
  "error": null
}
```

### 4.3 OCR error response

```json
{
  "assetId": "asset-12345",
  "status": "Failed",
  "text": null,
  "processingTimeMs": 0,
  "error": {
    "code": "OCR_PROCESSING_ERROR",
    "message": "Unable to recognize text from the image."
  }
}
```

### 4.4 OCR status values

| Status | Description |
|---|---|
| Pending | Waiting to be processed |
| Processing | OCR processing is in progress |
| Completed | Text recognition completed successfully |
| Failed | Text recognition failed |

## 5. Integrity & Report Service API

Integrity & Report Service is responsible for calculating SHA-256 hashes, maintaining integrity baselines, storing analysis results, and generating reports.

This service owns the system's analysis-result database.

### 5.1 Health check

**Endpoint**

`GET /health`

**Example response**

```json
{
  "status": "healthy",
  "service": "integrity-report-service",
  "database": "connected"
}
```

### 5.2 Submit analysis results and verify integrity

**Endpoint**

`POST /api/v1/analysis-results`

**Content-Type**

`multipart/form-data`

**Purpose**

Receive the original image and OCR results, calculate its SHA-256 hash, establish or compare an integrity baseline, and persist the analysis result.

**Request parameters**

| Parameter | Type | Required | Description |
|---|---|---|---|
| image | File | Yes | Original image content |
| assetId | String | Yes | Immich Asset ID |
| ocrResult | String (JSON) | Yes | OCR result serialized as JSON |
| analysisTimestamp | String | Yes | Time when analysis was initiated |

**Example OCR result**

```json
{
  "assetId": "asset-12345",
  "status": "Completed",
  "text": "Sample text recognized from the image",
  "processingTimeMs": 850,
  "error": null
}
```

**Example response**

```json
{
  "assetId": "asset-12345",
  "status": "Completed",
  "ocrStatus": "Completed",
  "integrityStatus": "BaselineCreated",
  "sha256": "example-sha256-value",
  "message": "Analysis result has been stored successfully."
}
```

### 5.3 Integrity status values

| Status | Description |
|---|---|
| BaselineCreated | First hash recorded for the asset |
| Verified | Current hash matches the stored baseline |
| Modified | Current hash differs from the stored baseline |
| Failed | Integrity processing failed |

The initial analysis establishes a baseline. Subsequent checks compare the newly calculated SHA-256 hash against the stored baseline hash.

### 5.4 Get analysis result by Asset ID

**Endpoint**

`GET /api/v1/analysis-results/{assetId}`

**Purpose**

Retrieve OCR results, integrity information, processing statuses, and timestamps for an asset.

**Example response**

```json
{
  "assetId": "asset-12345",
  "ocr": {
    "status": "Completed",
    "text": "Sample text recognized from the image"
  },
  "integrity": {
    "status": "Verified",
    "sha256": "example-sha256-value"
  },
  "overallStatus": "Completed",
  "createdAt": "2026-11-28T10:30:00Z",
  "updatedAt": "2026-11-28T10:30:00Z"
}
```

### 5.5 Get analysis results

**Endpoint**

`GET /api/v1/analysis-results`

**Purpose**

Retrieve a list of image analysis records.

**Optional query parameters**

| Parameter | Type | Description |
|---|---|---|
| status | String | Filter by overall processing status |
| ocrStatus | String | Filter by OCR status |
| integrityStatus | String | Filter by integrity status |
| page | Integer | Page number |
| pageSize | Integer | Number of records per page |

### 5.6 Generate or export reports

**Endpoint**

`GET /api/v1/reports/export`

**Purpose**

Export analysis data for reporting and evaluation.

**Query parameters**

| Parameter | Type | Description |
|---|---|---|
| format | String | Export format: json or csv |
| status | String | Optional status filter |
| from | String | Optional start date |
| to | String | Optional end date |

**Example**

`GET /api/v1/reports/export?format=csv`

Supported report contents:

- Total assets analyzed.
- Number of successful OCR operations.
- Number of failed OCR operations.
- Number of verified assets.
- Number of modified assets.
- Number of failed integrity operations.
- Processing statuses and timestamps.

## 6. Shared Data Models

### 6.1 Asset identification

| Field | Type | Description |
|---|---|---|
| assetId | String | Immich Asset ID |
| fileName | String | Original image filename, when available |
| mimeType | String | Image MIME type, when available |
| fileSize | Long | Image file size, when available |

The Immich Asset ID is the primary identifier used to correlate data across all services.

### 6.2 OCR result

| Field | Type | Description |
|---|---|---|
| assetId | String | Associated Immich Asset ID |
| status | String | OCR processing status |
| text | String | Recognized text |
| processingTimeMs | Long | OCR processing duration |
| error | Object | Error information, if applicable |

### 6.3 Integrity result

| Field | Type | Description |
|---|---|---|
| assetId | String | Associated Immich Asset ID |
| sha256 | String | Current SHA-256 hash |
| integrityStatus | String | BaselineCreated, Verified, Modified, or Failed |
| checkedAt | DateTime | Integrity-check timestamp |
| error | Object | Error information, if applicable |

### 6.4 Overall analysis result

| Field | Type | Description |
|---|---|---|
| assetId | String | Immich Asset ID |
| ocrStatus | String | OCR status |
| integrityStatus | String | Integrity status |
| overallStatus | String | Overall analysis status |
| createdAt | DateTime | Creation timestamp |
| updatedAt | DateTime | Last update timestamp |

## 7. Overall Processing Status

| Status | Description |
|---|---|
| Pending | Analysis has not started |
| Processing | One or more processing operations are running |
| Completed | OCR and integrity processing completed successfully |
| PartiallyCompleted | One operation succeeded and another failed |
| Failed | Required processing operations failed |

OCR and integrity statuses must be tracked independently. Failure in one operation should not erase the result of another successful operation.

## 8. Error Handling

### 8.1 Common HTTP status codes

| HTTP Status | Meaning |
|---|---|
| 200 OK | Request completed successfully |
| 202 Accepted | Request accepted for processing |
| 400 Bad Request | Invalid request data |
| 404 Not Found | Asset or analysis record not found |
| 409 Conflict | Conflicting processing request |
| 422 Unprocessable Entity | Invalid or unsupported image |
| 500 Internal Server Error | Unexpected service error |
| 503 Service Unavailable | Service unavailable |

### 8.2 Error response format

```json
{
  "assetId": "asset-12345",
  "status": "Failed",
  "error": {
    "code": "SERVICE_ERROR",
    "message": "The requested operation could not be completed."
  }
}
```

### 8.3 Error-handling principles

- Validate requests before processing.
- Use timeouts for service-to-service communication.
- Retry temporary failures when appropriate.
- Avoid infinite retry loops.
- Record errors for troubleshooting.
- Keep successful OCR results when integrity processing fails.
- Keep successful integrity results when OCR processing fails.
- Update the overall status based on the individual service results.

## 9. Immich API Integration

Integration Service communicates with Immich through its public API.

The following operations are required:

- Retrieve asset metadata.
- Retrieve image content.
- Identify assets eligible for analysis.
- Associate processing results with the Immich Asset ID.

Immich API endpoints and request formats will be verified against the installed Immich version before implementation.

The system will not directly modify Immich's internal database.

## 10. Security

- API credentials must not be hardcoded.
- Service configuration must use environment variables.
- API keys and passwords must not be committed to Git.
- Internal services should not expose unnecessary public endpoints.
- Uploaded image content must be validated.
- Error responses should not expose sensitive internal information.
- Database access should be restricted to authorized services.

## 11. Future Enhancements

- Asynchronous processing.
- Queue-based communication.
- Automatic asset discovery.
- Event-driven processing.
- Pagination and advanced filtering.
- Report generation in additional formats.
- Authentication and authorization for internal APIs.
- Monitoring and service metrics.

## 12. Implementation Status

This document defines the initial API contract for the project.

Endpoint implementation, validation rules, authentication, and detailed response schemas may be refined during development while maintaining the overall service responsibilities and Immich Asset ID correlation model.