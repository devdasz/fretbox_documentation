# Add Document Screen - User Guide

## Overview
The Add Document Screen allows administrators to create and submit documents with various types, links, and attachments. This guide covers the user flow, validation rules, and API testing details.

## Document Types
1. **Info** - General informational documents
2. **Form** - Form documents (PDFs, attachments)  
3. **Link** - Direct web links

## User Flow

### Step 1: Select Document Type
Choose one of three document types:
- **Info**: General documents with optional links/attachments
- **Form**: Form documents (link optional, attachment optional)
- **Link**: Direct links (link required)

### Step 2: Select Link Type (Info documents only)
For Info documents, choose link type:
- **Web**: Standard web URLs
- **PDF**: PDF document links
- **None**: No link (attachment becomes required)

### Step 3: Fill Document Details
- **Title**: Enter document title (3-40 characters, required)
- **Link**: Enter URL (conditional based on document/link type)

### Step 4: Add Attachment (Optional/Required)
- Upload image files (PNG, JPG, JPEG)
- Upload document files (PDF, DOC, DOCX)

## Validation Rules

### Document Type: Info
| Link Type | Link Required | Attachment Required | Rule |
|-----------|---------------|-------------------|------|
| Web       | Optional      | Optional          | Either link OR attachment must be provided |
| PDF       | Optional      | Optional          | Either link OR attachment must be provided |
| None      | Hidden        | **Required**      | Attachment is mandatory |

### Document Type: Form
| Link Type | Link Required | Attachment Required | Rule |
|-----------|---------------|-------------------|------|
| Web (auto)| Optional      | Optional          | Either link OR attachment must be provided |

### Document Type: Link
| Link Type | Link Required | Attachment Required | Rule |
|-----------|---------------|-------------------|------|
| Web (auto)| **Required**  | Optional          | Link is mandatory |

### Field Validation
- **Title**: Required, 3-40 characters
- **Link**: Must be valid HTTP/HTTPS URL when provided

## API Details

### Endpoint
- **URL**: `{base_url}/documentsNLinks`
- **Method**: `POST`
- **Content-Type**: `multipart/form-data`

### Request Parameters
```
title: string (required)
link: string (optional)
link_type: web|pdf|none
doc_type: info|form|link
document_file: file (optional)
```

### Response Format

#### Success Response
```json
{
  "error": false,
  "message": "Document added successfully"
}
```

#### Error Response
```json
{
  "error": true,
  "message": "Error message"
}
```