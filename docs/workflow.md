
# Image Processing Workflow

## 1. Purpose

This document describes the image processing workflow of the Immich Image Analysis System.

The workflow covers asset discovery, image retrieval, OCR processing, integrity verification, result storage, and report generation.

## 2. Workflow Overview

The system processes images managed by Immich through the Integration Service.

The Integration Service coordinates the OCR Service and Integrity & Report Service.

## 3. Processing Workflow

### Step 1 - Asset Discovery

The system identifies assets that need analysis.

Asset discovery may be initiated through:

- Manual analysis request
- Scheduled asset scanning
- Future event-driven integration

The initial implementation may use manual requests or scheduled scanning.

### Step 2 - Asset Identification

Integration Service retrieves asset information through Immich API.

The system identifies each asset using its Immich Asset ID.

The Asset ID is used to associate analysis results with the original image.

### Step 3 - Duplicate Processing Prevention

Before processing an asset, Integration Service checks whether an analysis record already exists for the asset.

The system should prevent unnecessary repeated processing.

Processing may be requested again when:

- The asset has not been analyzed
- Previous processing failed
- The user requests re-analysis
- The image or analysis configuration has changed

### Step 4 - Image Retrieval

Integration Service retrieves image content through the supported Immich API.

The service validates the image information before sending it to other services.

Validation may include:

- Asset ID
- Filename
- MIME type
- File size
- Image availability

### Step 5 - OCR Processing

Integration Service sends the image to OCR Service.

OCR Service performs text recognition and returns:

- Recognized text
- Text regions when supported
- Confidence values when supported
- Processing status
- Error information when applicable

Integration Service receives and associates the OCR result with the Immich Asset ID.

### Step 6 - Integrity Verification

Integration Service sends image content and asset identification information to Integrity & Report Service.

Integrity & Report Service calculates the SHA-256 hash of the image content.

The hash is recorded as an integrity reference.

The service may verify image integrity by comparing a newly calculated hash against a previously stored reference hash.

### Step 7 - Result Persistence

Analysis results are stored in PostgreSQL.

The stored information may include:

- Immich Asset ID
- Image metadata
- OCR text
- SHA-256 hash
- Integrity status
- Processing status
- Processing timestamps
- Error details

### Step 8 - Processing Status Update

The processing status is updated according to the workflow outcome.

Possible statuses include:

- Pending
- Processing
- Completed
- Failed
- Partially Completed

### Step 9 - Report Generation

Integrity & Report Service aggregates analysis results.

The system generates reports containing image references, OCR results, hash information, integrity status, and processing status.

Reports may be exported to:

- JSON
- CSV

Additional formats may be considered later.

## 4. Workflow Diagram

```mermaid
flowchart TD
    A[Asset Discovery] --> B[Identify Immich Asset ID]
    B --> C{Already Analyzed?}

    C -->|Yes| D[Skip or Re-analyze]
    C -->|No| E[Retrieve Image]

    D --> E
    E --> F[Send Image to OCR Service]
    E --> G[Send Image to Integrity Service]

    F --> H[Receive OCR Result]
    G --> I[Calculate SHA-256]
    I --> J[Verify Against Stored Hash if Available]

    H --> K[Collect Results]
    J --> K

    K --> L[Store Results in PostgreSQL]
    L --> M[Update Processing Status]
    M --> N[Generate Report]
```

## 5. Processing States

| Status | Description |
|---|---|
| Pending | Asset is waiting for processing |
| Processing | Analysis is currently running |
| Completed | Required analysis tasks completed successfully |
| Partially Completed | Some analysis tasks completed, others failed |
| Failed | Processing failed |

## 6. Error Handling

The system should handle errors independently for each service.

### Immich API errors

Examples:

- Authentication failure
- Asset not found
- Network timeout
- API unavailable

Expected behavior:

- Record the error
- Retry when appropriate
- Update processing status

### OCR errors

Examples:

- Unsupported image format
- Image cannot be decoded
- OCR engine error
- Service timeout

Expected behavior:

- Record OCR failure
- Preserve other successful analysis results
- Mark the overall process as partially completed when appropriate

### Integrity Service errors

Examples:

- Image retrieval or decoding error
- Hash calculation failure
- Database error
- Service unavailable

Expected behavior:

- Record the error
- Retry when appropriate
- Preserve OCR results if already available

### Database errors

Examples:

- Database unavailable
- Connection failure
- Transaction failure

Expected behavior:

- Record the error when possible
- Avoid silently losing analysis results
- Retry persistence operations when appropriate

## 7. Retry Strategy

Retry may be applied to temporary failures.

Examples:

- Network timeout
- HTTP 5xx response
- Temporary service unavailability

Permanent errors should not be retried indefinitely.

Retry behavior should use a configurable maximum number of attempts and delay between attempts.

## 8. Idempotency

The system should avoid creating duplicate analysis records for the same asset and analysis version.

The Immich Asset ID should be used as the asset reference.

A processing request may include an idempotency key or a unique combination of asset ID and analysis version.

Re-analysis should be explicitly supported.

## 9. Integrity Verification Concept

SHA-256 produces a hash value representing the content of an image.

The system records the calculated hash as a reference.

To verify integrity later, the system calculates the hash again and compares it with the reference hash.

- Matching hashes indicate that the compared file contents are identical with extremely high confidence.
- Different hashes indicate that the file contents have changed.

Integrity verification requires a reference hash recorded previously.

Calculating SHA-256 only once does not prove that an image has remained unchanged over time.

## 10. Report Contents

The report may contain:

- Immich Asset ID
- Filename
- Image type
- Image dimensions
- Image creation date
- OCR text
- SHA-256 hash
- Integrity verification status
- Analysis status
- Processing timestamp
- Error information

## 11. Future Enhancements

- Event-driven asset processing
- Automatic detection of new assets
- User-requested re-analysis
- OCR text search
- Duplicate image detection
- Processing dashboard
- Report filtering
- Bulk analysis
- Monitoring and metrics
