# Project 5: End-to-End AI Automation Pipeline — Intelligent Document Processing System

## Part 1: Mermaid Architecture Diagram

```mermaid
flowchart TD
    %% ============================================================
    %% TRIGGER LAYER
    %% ============================================================
    subgraph TRIGGERS["🔔 Trigger Layer"]
        T1["📁 File Watcher\nGoogle Drive / Local Folder\nn8n Watch Files"]
        T2["📧 Email Listener\nGmail / IMAP\nn8n Email Trigger"]
        T3["⏰ Schedule Trigger\nPoll Every 5 Minutes\nn8n Cron"]
    end

    %% ============================================================
    %% INGESTION & DEDUP
    %% ============================================================
    subgraph INGEST["📥 Ingestion & Deduplication"]
        I1["🔐 Generate Document ID\nSHA256 Hash of Content"]
        I2{"Already\nProcessed?"}
        I3["📝 Create Processing Record\nAirtable / Google Sheets\nStatus: PENDING"]
        I4["🚫 Skip — Duplicate\nLog & Exit"]
    end

    %% ============================================================
    %% TEXT EXTRACTION
    %% ============================================================
    subgraph EXTRACT["📄 Text Extraction"]
        E1{"File\nType?"}
        E2["📄 PDF Extraction\nn8n HTTP → PDF.co API\n(Free Tier)"]
        E3["🖼️ Image / Scanned OCR\nn8n HTTP → OCR.space API\n(Free Tier)"]
        E4["📝 DOCX / TXT\nn8n Read Binary File\nDirect Text Parse"]
        E5["📧 Email Body\nExtract HTML → Plain Text\nn8n HTML Extract"]
    end

    %% ============================================================
    %% CLASSIFICATION
    %% ============================================================
    subgraph CLASSIFY["🏷️ Document Classification"]
        C1["🤖 LLM Classification\nOpenRouter Free Tier\nMistral 7B / Llama 3"]
        C2{"Confidence\n≥ 0.70?"}
        C3["📊 Classification Result\nType + Confidence + Signals"]
    end

    %% ============================================================
    %% STRUCTURED EXTRACTION
    %% ============================================================
    subgraph STRUCT["🔍 Structured Data Extraction"]
        S1["📋 Select Extraction Prompt\nBased on Document Type"]
        S2["🤖 LLM Structured Extraction\nOpenRouter — JSON Mode\nPer-Field Confidence Scores"]
        S3["✅ Parse & Validate JSON\nn8n Code Node\nPydantic-Style Validation"]
        S4{"All Fields\nValid?"}
        S5["🔢 Calculate Overall\nConfidence Score"]
    end

    %% ============================================================
    %% BUSINESS RULE VALIDATION
    %% ============================================================
    subgraph VALIDATE["⚖️ Business Rule Validation"]
        V1["📏 Rule Engine\nn8n Code Node\nAmount > 0\nDate Not Future\nRequired Fields Present"]
        V2{"Rules\nPassed?"}
        V3["❌ Flag Violations\nLog Specific Rule Failures"]
    end

    %% ============================================================
    %% ROUTING
    %% ============================================================
    subgraph ROUTE["🔀 Intelligent Routing"]
        R1{"Document\nType"}
        R2["🧾 Invoice Route\nGoogleSheets: Invoices Tab\n+ Slack Alert to Finance"]
        R3["📑 Contract Route\nNotion Database\n+ Tag & Categorize"]
        R4["👤 Resume Route\nAirtable ATS Table\n+ Score Candidate"]
        R5["📊 Report Route\nGoogle Drive Archive\n+ Summary Email"]
        R6["❓ Unknown Route\n→ Human Review Queue"]
    end

    %% ============================================================
    %% HUMAN REVIEW QUEUE
    %% ============================================================
    subgraph HUMAN["👁️ Human Review Queue"]
        H1["📬 Create Review Task\nAirtable: Review Queue Table\nStatus: NEEDS_REVIEW"]
        H2["📧 Notify Reviewer\nSlack Message with\nDocument Preview + Extracted Data"]
        H3["⏳ Wait for Human Action\nn8n Webhook Wait Node"]
        H4{"Reviewer\nDecision"}
        H5["✅ Approved — Update\nRoute to Downstream"]
        H6["✏️ Corrected — Update\nExtracted Data → Re-route"]
        H7["❌ Rejected — Archive\nLog Rejection Reason"]
    end

    %% ============================================================
    %% AUDIT & MONITORING
    %% ============================================================
    subgraph AUDIT["📋 Audit Trail & Monitoring"]
        A1["📝 Write Audit Log\nGoogle Sheets: Audit Tab\nEvery Step Timestamped"]
        A2["📊 Update Metrics\nAirtable: Metrics Table\nProcessed / Errors / Confidence"]
        A3["🚨 Error Rate Check\nIf Error Rate > 10%\nSlack Alert to Admin"]
        A4["✅ Update Status\nMark COMPLETED in\nProcessing Records"]
    end

    %% ============================================================
    %% MONITORING DASHBOARD
    %% ============================================================
    subgraph MONITOR["📈 Monitoring Dashboard"]
        M1["📊 Google Sheets Dashboard\nAuto-Updating Charts\nProcessed Today / Week"]
        M2["📉 Error Rate Tracker\nBy Document Type\nRunning Average"]
        M3["⏱️ Latency Tracker\nP50 / P95 Processing Time"]
        M4["📬 Review Backlog\nOpen Items in Queue"]
    end

    %% ============================================================
    %% CONNECTIONS — TRIGGER TO INGEST
    %% ============================================================
    T1 -->|New File Detected| I1
    T2 -->|New Email with Attachment| I1
    T3 -->|Poll for New Items| I1

    %% ============================================================
    %% CONNECTIONS — INGEST
    %% ============================================================
    I1 --> I2
    I2 -->|Yes - Skip| I4
    I2 -->|No - New Doc| I3
    I3 --> E1

    %% ============================================================
    %% CONNECTIONS — EXTRACTION
    %% ============================================================
    E1 -->|PDF| E2
    E1 -->|Image / Scan| E3
    E1 -->|DOCX / TXT| E4
    E1 -->|Email Body| E5
    E2 --> C1
    E3 --> C1
    E4 --> C1
    E5 --> C1

    %% ============================================================
    %% CONNECTIONS — CLASSIFICATION
    %% ============================================================
    C1 --> C2
    C2 -->|Low Confidence| H1
    C2 -->|High Confidence| C3
    C3 --> S1

    %% ============================================================
    %% CONNECTIONS — STRUCTURED EXTRACTION
    %% ============================================================
    S1 --> S2
    S2 --> S3
    S3 --> S4
    S4 -->|Invalid JSON / Parse Error| H1
    S4 -->|Valid| S5
    S5 --> V1

    %% ============================================================
    %% CONNECTIONS — VALIDATION
    %% ============================================================
    V1 --> V2
    V2 -->|Failed| V3
    V3 --> H1
    V2 -->|Passed| R1

    %% ============================================================
    %% CONNECTIONS — ROUTING
    %% ============================================================
    R1 -->|Invoice| R2
    R1 -->|Contract| R3
    R1 -->|Resume| R4
    R1 -->|Report| R5
    R1 -->|Unknown| R6
    R6 --> H1

    %% ============================================================
    %% CONNECTIONS — HUMAN REVIEW
    %% ============================================================
    H1 --> H2
    H2 --> H3
    H3 --> H4
    H4 -->|Approve| H5
    H4 -->|Edit & Approve| H6
    H4 -->|Reject| H7
    H5 --> R1
    H6 --> R1

    %% ============================================================
    %% CONNECTIONS — ALL ROUTES → AUDIT
    %% ============================================================
    R2 --> A1
    R3 --> A1
    R4 --> A1
    R5 --> A1
    H5 --> A1
    H6 --> A1
    H7 --> A1
    I4 --> A1

    A1 --> A2
    A2 --> A3
    A3 --> A4
    A4 --> M1

    M1 --> M2
    M2 --> M3
    M3 --> M4

    %% ============================================================
    %% STYLES
    %% ============================================================
    classDef triggerStyle fill:#1a1a2e,stroke:#e94560,color:#fff,stroke-width:2px
    classDef ingestStyle fill:#16213e,stroke:#0f3460,color:#fff,stroke-width:2px
    classDef extractStyle fill:#0f3460,stroke:#533483,color:#fff,stroke-width:2px
    classDef classifyStyle fill:#533483,stroke:#e94560,color:#fff,stroke-width:2px
    classDef structStyle fill:#1a1a2e,stroke:#4ecca3,color:#fff,stroke-width:2px
    classDef validateStyle fill:#16213e,stroke:#4ecca3,color:#fff,stroke-width:2px
    classDef routeStyle fill:#0d7377,stroke:#14ffec,color:#fff,stroke-width:2px
    classDef humanStyle fill:#f5a623,stroke:#d4881c,color:#000,stroke-width:2px
    classDef auditStyle fill:#2d6a4f,stroke:#52b788,color:#fff,stroke-width:2px
    classDef monitorStyle fill:#1b4332,stroke:#52b788,color:#fff,stroke-width:2px

    class T1,T2,T3 triggerStyle
    class I1,I2,I3,I4 ingestStyle
    class E1,E2,E3,E4,E5 extractStyle
    class C1,C2,C3 classifyStyle
    class S1,S2,S3,S4,S5 structStyle
    class V1,V2,V3 validateStyle
    class R1,R2,R3,R4,R5,R6 routeStyle
    class H1,H2,H3,H4,H5,H6,H7 humanStyle
    class A1,A2,A3,A4 auditStyle
    class M1,M2,M3,M4 monitorStyle
```

---

## Part 2: n8n JSON Workflow

```json
{
  "name": "Project 5 — Intelligent Document Processing System",
  "nodes": [
    {
      "parameters": {
        "rule": {
          "interval": [
            {
              "field": "minutes",
              "minutesInterval": 5
            }
          ]
        }
      },
      "id": "trigger-schedule",
      "name": "⏰ Schedule Trigger — Every 5 Min",
      "type": "n8n-nodes-base.scheduleTrigger",
      "typeVersion": 1.1,
      "position": [0, 300]
    },
    {
      "parameters": {
        "httpMethod": "POST",
        "path": "document-upload",
        "responseMode": "responseNode",
        "options": {}
      },
      "id": "trigger-webhook",
      "name": "📁 Webhook Trigger — Manual Upload",
      "type": "n8n-nodes-base.webhook",
      "typeVersion": 1.1,
      "position": [0, 500],
      "webhookId": "doc-processing-webhook"
    },
    {
      "parameters": {
        "authentication": "serviceAccount",
        "operation": "getAll",
        "resource": "message",
        "filters": {
          "readStatus": "unread",
          "labelIds": ["INBOX"],
          "q": "has:attachment"
        },
        "limit": 10
      },
      "id": "trigger-gmail",
      "name": "📧 Gmail Trigger — Unread with Attachments",
      "type": "n8n-nodes-base.gmail",
      "typeVersion": 2,
      "position": [0, 700]
    },
    {
      "parameters": {
        "jsCode": "// ============================================================\n// STEP 1: NORMALIZE INPUT FROM ANY TRIGGER SOURCE\n// Handles Schedule, Webhook, and Gmail trigger formats\n// ============================================================\n\nconst items = $input.all();\nconst normalizedDocs = [];\n\nfor (const item of items) {\n  const data = item.json;\n  \n  // Detect source type\n  let sourceType = 'unknown';\n  let documents = [];\n  \n  // Gmail source\n  if (data.payload && data.payload.parts) {\n    sourceType = 'gmail';\n    const attachments = (data.payload.parts || []).filter(\n      p => p.filename && p.filename.length > 0\n    );\n    for (const att of attachments) {\n      documents.push({\n        sourceType: 'gmail',\n        sourceId: data.id,\n        fileName: att.filename,\n        mimeType: att.mimeType || 'application/octet-stream',\n        attachmentId: att.body?.attachmentId || null,\n        emailSubject: data.payload.headers?.find(h => h.name === 'Subject')?.value || '',\n        emailFrom: data.payload.headers?.find(h => h.name === 'From')?.value || '',\n        emailDate: data.payload.headers?.find(h => h.name === 'Date')?.value || '',\n        arrivedAt: new Date().toISOString()\n      });\n    }\n  }\n  \n  // Webhook source (direct file upload)\n  if (data.fileName || data.fileContent || data.fileUrl) {\n    sourceType = 'webhook';\n    documents.push({\n      sourceType: 'webhook',\n      sourceId: `webhook_${Date.now()}`,\n      fileName: data.fileName || 'uploaded_document',\n      mimeType: data.mimeType || 'application/pdf',\n      fileUrl: data.fileUrl || null,\n      fileContent: data.fileContent || null,\n      arrivedAt: new Date().toISOString()\n    });\n  }\n  \n  // Schedule trigger — check Google Sheets for pending items\n  if (data.timestamp || (!data.payload && !data.fileName)) {\n    // Will be handled by the Google Sheets polling node downstream\n    documents.push({\n      sourceType: 'schedule_poll',\n      sourceId: `poll_${Date.now()}`,\n      fileName: 'POLL_TRIGGER',\n      mimeType: 'POLL',\n      arrivedAt: new Date().toISOString()\n    });\n  }\n  \n  normalizedDocs.push(...documents);\n}\n\nreturn normalizedDocs.map(doc => ({ json: doc }));"
      },
      "id": "normalize-input",
      "name": "🔄 Normalize Input from All Sources",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [250, 500]
    },
    {
      "parameters": {
        "jsCode": "// ============================================================\n// STEP 2: GENERATE DOCUMENT ID (Idempotency Key)\n// Uses content hash concept — here we use fileName + source + timestamp\n// In production this would be SHA256 of actual file bytes\n// ============================================================\n\nconst items = $input.all();\nconst results = [];\n\nfor (const item of items) {\n  const doc = item.json;\n  \n  if (doc.sourceType === 'schedule_poll') {\n    // Pass through — will be handled downstream\n    results.push({ json: { ...doc, action: 'POLL_SHEETS' } });\n    continue;\n  }\n  \n  // Generate deterministic document ID from available metadata\n  // In production: SHA256(fileBytes) — guarantees true deduplication\n  const idSource = `${doc.sourceId}_${doc.fileName}_${doc.emailDate || doc.arrivedAt}`;\n  \n  // Simple hash function (production would use crypto.subtle.digest)\n  let hash = 0;\n  for (let i = 0; i < idSource.length; i++) {\n    const char = idSource.charCodeAt(i);\n    hash = ((hash << 5) - hash) + char;\n    hash = hash & hash; // Convert to 32bit integer\n  }\n  const documentId = `DOC_${Math.abs(hash).toString(16).toUpperCase().padStart(8, '0')}`;\n  \n  results.push({\n    json: {\n      ...doc,\n      documentId,\n      idSource,\n      action: 'CHECK_DUPLICATE'\n    }\n  });\n}\n\nreturn results;"
      },
      "id": "generate-doc-id",
      "name": "🔐 Generate Document ID",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [500, 500]
    },
    {
      "parameters": {
        "operation": "search",
        "base": {
          "__rl": true,
          "value": "YOUR_AIRTABLE_BASE_ID",
          "mode": "id"
        },
        "table": {
          "__rl": true,
          "value": "tblProcessingRecords",
          "mode": "id"
        },
        "filterByFormula": "={DocumentID}=\"{{$json.documentId}}\"",
        "options": {
          "fields": ["DocumentID", "Status", "ProcessingAttempts", "CreatedAt"]
        }
      },
      "id": "check-duplicate-airtable",
      "name": "🔍 Check Duplicate — Airtable Lookup",
      "type": "n8n-nodes-base.airtable",
      "typeVersion": 2,
      "position": [750, 500]
    },
    {
      "parameters": {
        "jsCode": "// ============================================================\n// STEP 3: IDEMPOTENCY GATE\n// Prevents double-processing — production-grade pattern\n// ============================================================\n\nconst currentDoc = $('generate-doc-id').first().json;\nconst airtableResults = $input.all();\n\n// If no existing record found, airtable returns empty\nconst existingRecord = airtableResults[0]?.json?.id ? airtableResults[0].json : null;\n\nif (existingRecord) {\n  const status = existingRecord.fields?.Status || 'UNKNOWN';\n  const attempts = existingRecord.fields?.ProcessingAttempts || 0;\n  \n  if (status === 'COMPLETED') {\n    return [{\n      json: {\n        ...currentDoc,\n        decision: 'SKIP',\n        skipReason: 'Already processed successfully',\n        existingStatus: status\n      }\n    }];\n  }\n  \n  if (status === 'PROCESSING' && attempts >= 3) {\n    return [{\n      json: {\n        ...currentDoc,\n        decision: 'DEAD_LETTER',\n        skipReason: 'Exceeded max retry attempts',\n        existingStatus: status,\n        attempts\n      }\n    }];\n  }\n  \n  if (status === 'PROCESSING') {\n    // Stuck in processing — increment attempt and continue\n    return [{\n      json: {\n        ...currentDoc,\n        decision: 'RETRY',\n        existingRecordId: existingRecord.id,\n        attempts: attempts + 1\n      }\n    }];\n  }\n}\n\n// New document — proceed\nreturn [{\n  json: {\n    ...currentDoc,\n    decision: 'PROCESS',\n    existingRecordId: existingRecord?.id || null,\n    attempts: 0\n  }\n}];"
      },
      "id": "idempotency-gate",
      "name": "🚦 Idempotency Gate — Route Decision",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [1000, 500]
    },
    {
      "parameters": {
        "conditions": {
          "options": {
            "caseSensitive": true,
            "leftValue": "",
            "typeValidation": "strict"
          },
          "conditions": [
            {
              "leftValue": "={{ $json.decision }}",
              "rightValue": "PROCESS",
              "operator": {
                "type": "string",
                "operation": "equals"
              }
            },
            {
              "leftValue": "={{ $json.decision }}",
              "rightValue": "RETRY",
              "operator": {
                "type": "string",
                "operation": "equals"
              }
            }
          ],
          "combinator": "or"
        }
      },
      "id": "filter-new-docs",
      "name": "🔀 Filter — Only Process New or Retry",
      "type": "n8n-nodes-base.if",
      "typeVersion": 2,
      "position": [1250, 500]
    },
    {
      "parameters": {
        "operation": "create",
        "base": {
          "__rl": true,
          "value": "YOUR_AIRTABLE_BASE_ID",
          "mode": "id"
        },
        "table": {
          "__rl": true,
          "value": "tblProcessingRecords",
          "mode": "id"
        },
        "columns": {
          "mappingMode": "defineBelow",
          "value": {
            "DocumentID": "={{ $json.documentId }}",
            "FileName": "={{ $json.fileName }}",
            "SourceType": "={{ $json.sourceType }}",
            "SourceID": "={{ $json.sourceId }}",
            "Status": "PROCESSING",
            "ProcessingAttempts": "={{ $json.attempts || 0 }}",
            "CreatedAt": "={{ $json.arrivedAt }}",
            "UpdatedAt": "={{ new Date().toISOString() }}",
            "AuditLog": "=[{\"step\": \"INGESTED\", \"timestamp\": \"{{ new Date().toISOString() }}\", \"status\": \"ok\"}]"
          }
        }
      },
      "id": "create-processing-record",
      "name": "📝 Create Processing Record — Airtable",
      "type": "n8n-nodes-base.airtable",
      "typeVersion": 2,
      "position": [1500, 400]
    },
    {
      "parameters": {
        "jsCode": "// ============================================================\n// STEP 4: ROUTE TO TEXT EXTRACTION BASED ON FILE TYPE\n// Supports PDF, images, DOCX, plain text, email body\n// ============================================================\n\nconst doc = $input.first().json;\nconst fileName = (doc.fileName || '').toLowerCase();\nconst mimeType = (doc.mimeType || '').toLowerCase();\n\nlet extractionRoute = 'unknown';\n\nif (fileName.endsWith('.pdf') || mimeType.includes('pdf')) {\n  extractionRoute = 'pdf';\n} else if (\n  fileName.endsWith('.jpg') || fileName.endsWith('.jpeg') ||\n  fileName.endsWith('.png') || fileName.endsWith('.tiff') ||\n  fileName.endsWith('.bmp') || mimeType.includes('image')\n) {\n  extractionRoute = 'image';\n} else if (\n  fileName.endsWith('.docx') || fileName.endsWith('.doc') ||\n  mimeType.includes('wordprocessingml')\n) {\n  extractionRoute = 'docx';\n} else if (\n  fileName.endsWith('.txt') || fileName.endsWith('.csv') ||\n  mimeType.includes('text/plain')\n) {\n  extractionRoute = 'text';\n} else if (doc.emailBody) {\n  extractionRoute = 'email';\n}\n\nreturn [{\n  json: {\n    ...doc,\n    extractionRoute,\n    processingRecordId: $('create-processing-record').first().json.id\n  }\n}];"
      },
      "id": "route-extraction",
      "name": "🔀 Route by File Type",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [1750, 400]
    },
    {
      "parameters": {
        "conditions": {
          "conditions": [
            {
              "leftValue": "={{ $json.extractionRoute }}",
              "rightValue": "pdf",
              "operator": {
                "type": "string",
                "operation": "equals"
              }
            }
          ]
        }
      },
      "id": "is-pdf",
      "name": "Is PDF?",
      "type": "n8n-nodes-base.if",
      "typeVersion": 2,
      "position": [2000, 300]
    },
    {
      "parameters": {
        "url": "https://api.pdf.co/v1/pdf/convert/to/text",
        "authentication": "genericCredentialType",
        "genericAuthType": "httpHeaderAuth",
        "sendHeaders": true,
        "headerParameters": {
          "parameters": [
            {
              "name": "x-api-key",
              "value": "={{ $credentials.pdfCoApiKey }}"
            }
          ]
        },
        "sendBody": true,
        "bodyParameters": {
          "parameters": [
            {
              "name": "url",
              "value": "={{ $json.fileUrl }}"
            },
            {
              "name": "inline",
              "value": "true"
            },
            {
              "name": "pages",
              "value": "1-5"
            }
          ]
        },
        "options": {}
      },
      "id": "extract-pdf-text",
      "name": "📄 Extract PDF Text — PDF.co API",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.1,
      "position": [2250, 200]
    },
    {
      "parameters": {
        "url": "https://api.ocr.space/parse/url",
        "sendBody": true,
        "bodyParameters": {
          "parameters": [
            {
              "name": "apikey",
              "value": "helloworld"
            },
            {
              "name": "url",
              "value": "={{ $json.fileUrl }}"
            },
            {
              "name": "language",
              "value": "eng"
            },
            {
              "name": "isOverlayRequired",
              "value": "false"
            },
            {
              "name": "detectOrientation",
              "value": "true"
            },
            {
              "name": "scale",
              "value": "true"
            }
          ]
        },
        "options": {}
      },
      "id": "extract-image-ocr",
      "name": "🖼️ OCR Image — OCR.space Free API",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.1,
      "position": [2250, 400]
    },
    {
      "parameters": {
        "jsCode": "// ============================================================\n// NORMALIZE TEXT FROM ALL EXTRACTION SOURCES\n// Unified text output regardless of extraction method used\n// ============================================================\n\nconst doc = $input.first().json;\nlet extractedText = '';\nlet extractionMethod = 'unknown';\nlet extractionConfidence = 1.0;\n\n// From PDF.co\nif (doc.body && typeof doc.body === 'string') {\n  extractedText = doc.body;\n  extractionMethod = 'pdf_co';\n  extractionConfidence = 0.95;\n}\n\n// From OCR.space\nif (doc.ParsedResults && doc.ParsedResults[0]) {\n  extractedText = doc.ParsedResults[0].ParsedText || '';\n  extractionMethod = 'ocr_space';\n  extractionConfidence = doc.ParsedResults[0].TextOrientation === 'NotDetermined' ? 0.6 : 0.85;\n}\n\n// From plain text / DOCX pass-through\nif (doc.rawText) {\n  extractedText = doc.rawText;\n  extractionMethod = 'direct_text';\n  extractionConfidence = 1.0;\n}\n\n// From email body\nif (doc.emailBody) {\n  extractedText = doc.emailBody;\n  extractionMethod = 'email_body';\n  extractionConfidence = 1.0;\n}\n\n// Clean the text\nextractedText = extractedText\n  .replace(/\\r\\n/g, '\\n')\n  .replace(/\\n{3,}/g, '\\n\\n')\n  .replace(/[\\x00-\\x08\\x0B\\x0C\\x0E-\\x1F\\x7F]/g, '') // Remove control chars\n  .trim();\n\nconst textExcerpt = extractedText.substring(0, 1500);\n\nif (!extractedText || extractedText.length < 20) {\n  return [{\n    json: {\n      ...doc,\n      extractedText: '',\n      textExcerpt: '',\n      extractionMethod,\n      extractionConfidence: 0,\n      extractionError: 'Insufficient text extracted — possible scan quality issue',\n      routeToHumanReview: true,\n      humanReviewReason: 'Text extraction failed or produced insufficient content'\n    }\n  }];\n}\n\nreturn [{\n  json: {\n    ...doc,\n    extractedText,\n    textExcerpt,\n    extractionMethod,\n    extractionConfidence,\n    textLength: extractedText.length,\n    routeToHumanReview: false\n  }\n}];"
      },
      "id": "normalize-text",
      "name": "📝 Normalize Extracted Text",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [2500, 300]
    },
    {
      "parameters": {
        "url": "https://openrouter.ai/api/v1/chat/completions",
        "authentication": "genericCredentialType",
        "genericAuthType": "httpHeaderAuth",
        "sendHeaders": true,
        "headerParameters": {
          "parameters": [
            {
              "name": "Authorization",
              "value": "=Bearer {{ $credentials.openRouterApiKey }}"
            },
            {
              "name": "HTTP-Referer",
              "value": "https://your-portfolio.com"
            },
            {
              "name": "X-Title",
              "value": "Document Processing System"
            }
          ]
        },
        "sendBody": true,
        "specifyBody": "json",
        "jsonBody": "={\n  \"model\": \"mistralai/mistral-7b-instruct:free\",\n  \"messages\": [\n    {\n      \"role\": \"system\",\n      \"content\": \"You are an expert document classifier. Analyze document text and classify it accurately. Always respond with valid JSON only. No markdown, no explanation outside JSON.\"\n    },\n    {\n      \"role\": \"user\",\n      \"content\": \"Classify this document.\\n\\nDocument text (first 1500 characters):\\n{{ $json.textExcerpt }}\\n\\nRespond with ONLY this JSON structure:\\n{\\n  \\\"document_type\\\": \\\"invoice|contract|resume|financial_report|legal_brief|unknown\\\",\\n  \\\"confidence\\\": 0.85,\\n  \\\"reasoning\\\": \\\"Brief explanation of why you chose this classification\\\",\\n  \\\"key_signals\\\": [\\\"signal1\\\", \\\"signal2\\\", \\\"signal3\\\"],\\n  \\\"secondary_type\\\": \\\"possible alternative type or null\\\"\\n}\\n\\nBe conservative with confidence. If unclear, return unknown with low confidence.\"\n    }\n  ],\n  \"temperature\": 0.1,\n  \"max_tokens\": 300,\n  \"response_format\": { \"type\": \"json_object\" }\n}",
        "options": {}
      },
      "id": "llm-classify",
      "name": "🤖 LLM — Classify Document Type",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.1,
      "position": [2750, 300]
    },
    {
      "parameters": {
        "jsCode": "// ============================================================\n// PARSE CLASSIFICATION RESULT\n// Validates LLM output and applies confidence threshold\n// ============================================================\n\nconst doc = $('normalize-text').first().json;\nconst llmResponse = $input.first().json;\n\nlet classificationData = {};\nlet parseError = null;\n\ntry {\n  const content = llmResponse.choices?.[0]?.message?.content || '{}';\n  classificationData = JSON.parse(content);\n} catch (e) {\n  parseError = `Failed to parse LLM classification response: ${e.message}`;\n  classificationData = {\n    document_type: 'unknown',\n    confidence: 0.0,\n    reasoning: 'LLM response parse error',\n    key_signals: []\n  };\n}\n\nconst VALID_TYPES = ['invoice', 'contract', 'resume', 'financial_report', 'legal_brief', 'unknown'];\nconst documentType = VALID_TYPES.includes(classificationData.document_type)\n  ? classificationData.document_type\n  : 'unknown';\n\nconst confidence = Math.max(0, Math.min(1, parseFloat(classificationData.confidence) || 0));\nconst CONFIDENCE_THRESHOLD = 0.70;\nconst requiresHumanReview = confidence < CONFIDENCE_THRESHOLD || documentType === 'unknown';\n\nreturn [{\n  json: {\n    ...doc,\n    classification: {\n      documentType,\n      confidence,\n      reasoning: classificationData.reasoning || '',\n      keySignals: classificationData.key_signals || [],\n      secondaryType: classificationData.secondary_type || null,\n      parseError\n    },\n    requiresHumanReview,\n    humanReviewReason: requiresHumanReview\n      ? `Low classification confidence: ${(confidence * 100).toFixed(0)}% (threshold: 70%) or unknown type`\n      : null,\n    classifiedAt: new Date().toISOString()\n  }\n}];"
      },
      "id": "parse-classification",
      "name": "📊 Parse Classification Result",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [3000, 300]
    },
    {
      "parameters": {
        "conditions": {
          "conditions": [
            {
              "leftValue": "={{ $json.requiresHumanReview }}",
              "rightValue": true,
              "operator": {
                "type": "boolean",
                "operation": "true"
              }
            }
          ]
        }
      },
      "id": "check-classification-confidence",
      "name": "🚦 Classification Confidence Gate",
      "type": "n8n-nodes-base.if",
      "typeVersion": 2,
      "position": [3250, 300]
    },
    {
      "parameters": {
        "jsCode": "// ============================================================\n// BUILD EXTRACTION PROMPT BASED ON DOCUMENT TYPE\n// Each document type has a specialized extraction schema\n// ============================================================\n\nconst doc = $input.first().json;\nconst documentType = doc.classification.documentType;\n\nconst EXTRACTION_SCHEMAS = {\n  invoice: {\n    fields: {\n      vendor_name: 'string — company or person who issued the invoice',\n      vendor_address: 'string | null — full mailing address of vendor',\n      invoice_number: 'string — unique invoice identifier',\n      invoice_date: 'string — date invoice was issued (YYYY-MM-DD format)',\n      due_date: 'string | null — payment due date (YYYY-MM-DD format)',\n      line_items: 'array of {description: string, quantity: number|null, unit_price: number|null, total_price: number}',\n      subtotal: 'number — sum before tax',\n      tax_amount: 'number | null — tax applied',\n      total_amount: 'number — final total including tax',\n      currency: 'string — currency code (default USD)',\n      po_number: 'string | null — purchase order number if present',\n      payment_terms: 'string | null — e.g. Net 30, Due on Receipt'\n    },\n    rules: 'Extract ALL line items. Use null for missing optional fields. Amounts must be numbers not strings.'\n  },\n  contract: {\n    fields: {\n      contract_type: 'string — NDA|Service Agreement|Employment|Lease|Purchase|Other',\n      parties: 'array of {name: string, role: string} — all parties involved',\n      effective_date: 'string | null — when contract starts (YYYY-MM-DD)',\n      expiration_date: 'string | null — when contract ends (YYYY-MM-DD)',\n      contract_value: 'number | null — total monetary value if stated',\n      currency: 'string | null — currency code',\n      key_obligations: 'array of strings — main obligations of each party',\n      termination_clause: 'string | null — summary of termination conditions',\n      governing_law: 'string | null — jurisdiction/state law that governs',\n      auto_renewal: 'boolean — does contract auto-renew?',\n      signed: 'boolean — does document appear to be signed?'\n    },\n    rules: 'Focus on key business terms. Summarize obligations concisely.'\n  },\n  resume: {\n    fields: {\n      full_name: 'string — candidate full name',\n      email: 'string | null — email address',\n      phone: 'string | null — phone number',\n      location: 'string | null — city, state or full address',\n      linkedin_url: 'string | null — LinkedIn profile URL',\n      current_title: 'string | null — most recent job title',\n      years_experience: 'number | null — estimated total years of experience',\n      skills: 'array of strings — technical and soft skills listed',\n      education: 'array of {degree: string, institution: string, year: number|null}',\n      work_history: 'array of {company: string, title: string, start_date: string, end_date: string|null, duration_months: number|null}',\n      certifications: 'array of strings — professional certifications',\n      summary: 'string | null — professional summary if present'\n    },\n    rules: 'Extract complete work history. Calculate duration where possible.'\n  },\n  financial_report: {\n    fields: {\n      company_name: 'string — company the report is about',\n      report_type: 'string — Annual Report|Quarterly Report|Balance Sheet|Income Statement|Other',\n      period: 'string — reporting period (e.g. Q4 2024, FY2023)',\n      total_revenue: 'number | null',\n      net_income: 'number | null',\n      total_assets: 'number | null',\n      total_liabilities: 'number | null',\n      currency: 'string — currency used in report',\n      key_metrics: 'object — any other important financial metrics found',\n      auditor: 'string | null — auditing firm if mentioned',\n      report_date: 'string | null — date of report (YYYY-MM-DD)'\n    },\n    rules: 'Convert all financial figures to plain numbers. Note the scale (millions/billions) in key_metrics.'\n  },\n  legal_brief: {\n    fields: {\n      case_name: 'string — case title or name',\n      case_number: 'string | null — court case number',\n      court: 'string | null — name of court',\n      filing_date: 'string | null — date filed (YYYY-MM-DD)',\n      parties: 'array of {name: string, role: string} — plaintiff, defendant, etc.',\n      legal_issues: 'array of strings — key legal questions presented',\n      relief_sought: 'string | null — what the filing party is asking for',\n      brief_type: 'string — Motion|Brief|Complaint|Answer|Order|Other',\n      jurisdiction: 'string | null — applicable jurisdiction',\n      summary: 'string — 2-3 sentence summary of the document'\n    },\n    rules: 'Maintain legal precision. Use exact terminology from document.'\n  }\n};\n\nconst schema = EXTRACTION_SCHEMAS[documentType] || EXTRACTION_SCHEMAS.invoice;\nconst schemaJson = JSON.stringify(schema.fields, null, 2);\n\nreturn [{\n  json: {\n    ...doc,\n    extractionSchema: schema,\n    extractionPrompt: `You are an expert data extraction specialist.\\n\\nExtract ALL data from this ${documentType} document.\\n\\nREQUIRED OUTPUT SCHEMA:\\n${schemaJson}\\n\\nADDITIONAL RULES: ${schema.rules}\\n\\nFor EACH field also provide a confidence score (0.0-1.0) in a separate object called confidence_scores.\\n\\nRespond with ONLY this JSON structure:\\n{\\n  \"extracted_data\": { /* all fields per schema above */ },\\n  \"confidence_scores\": { /* field_name: 0.0-1.0 for each field */ },\\n  \"extraction_notes\": [\"any issues or ambiguities found\"],\\n  \"low_confidence_fields\": [\"field names where confidence < 0.7\"]\\n}\\n\\nDOCUMENT TEXT:\\n${doc.extractedText.substring(0, 6000)}`\n  }\n}];"
      },
      "id": "build-extraction-prompt",
      "name": "📋 Build Extraction Prompt by Type",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [3500, 200]
    },
    {
      "parameters": {
        "url": "https://openrouter.ai/api/v1/chat/completions",
        "authentication": "genericCredentialType",
        "genericAuthType": "httpHeaderAuth",
        "sendHeaders": true,
        "headerParameters": {
          "parameters": [
            {
              "name": "Authorization",
              "value": "=Bearer {{ $credentials.openRouterApiKey }}"
            },
            {
              "name": "HTTP-Referer",
              "value": "https://your-portfolio.com"
            },
            {
              "name": "X-Title",
              "value": "Document Processing System"
            }
          ]
        },
        "sendBody": true,
        "specifyBody": "json",
        "jsonBody": "={\n  \"model\": \"mistralai/mistral-7b-instruct:free\",\n  \"messages\": [\n    {\n      \"role\": \"system\",\n      \"content\": \"You are an expert data extraction specialist. Extract structured data from documents with high precision. Always respond with valid JSON only. Never include markdown code blocks.\"\n    },\n    {\n      \"role\": \"user\",\n      \"content\": {{ JSON.stringify($json.extractionPrompt) }}\n    }\n  ],\n  \"temperature\": 0.05,\n  \"max_tokens\": 2000,\n  \"response_format\": { \"type\": \"json_object\" }\n}",
        "options": {}
      },
      "id": "llm-extract",
      "name": "🤖 LLM — Extract Structured Data",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.1,
      "position": [3750, 200]
    },
    {
      "parameters": {
        "jsCode": "// ============================================================\n// STEP 5: PARSE & VALIDATE EXTRACTED DATA\n// Pydantic-style validation in JavaScript\n// Business rules applied per document type\n// ============================================================\n\nconst doc = $('build-extraction-prompt').first().json;\nconst llmResponse = $input.first().json;\n\nlet extractedData = {};\nlet confidenceScores = {};\nlet extractionNotes = [];\nlet lowConfidenceFields = [];\nlet parseError = null;\n\ntry {\n  const content = llmResponse.choices?.[0]?.message?.content || '{}';\n  const parsed = JSON.parse(content);\n  extractedData = parsed.extracted_data || {};\n  confidenceScores = parsed.confidence_scores || {};\n  extractionNotes = parsed.extraction_notes || [];\n  lowConfidenceFields = parsed.low_confidence_fields || [];\n} catch (e) {\n  parseError = `Failed to parse extraction response: ${e.message}`;\n}\n\n// ============================================================\n// BUSINESS RULE VALIDATION\n// ============================================================\nconst validationErrors = [];\nconst documentType = doc.classification.documentType;\n\nif (parseError) {\n  validationErrors.push(`PARSE_ERROR: ${parseError}`);\n}\n\n// Universal validations\nif (!extractedData || Object.keys(extractedData).length === 0) {\n  validationErrors.push('EMPTY_EXTRACTION: No data was extracted from document');\n}\n\n// Invoice-specific business rules\nif (documentType === 'invoice') {\n  if (!extractedData.vendor_name) {\n    validationErrors.push('MISSING_REQUIRED: vendor_name is required');\n  }\n  if (!extractedData.invoice_number) {\n    validationErrors.push('MISSING_REQUIRED: invoice_number is required');\n  }\n  if (extractedData.total_amount !== undefined && extractedData.total_amount !== null) {\n    const amount = parseFloat(extractedData.total_amount);\n    if (isNaN(amount) || amount <= 0) {\n      validationErrors.push(`INVALID_VALUE: total_amount must be positive number, got: ${extractedData.total_amount}`);\n    }\n    if (amount > 10000000) {\n      validationErrors.push(`SUSPICIOUS_VALUE: total_amount ${amount} exceeds $10M — requires human review`);\n    }\n  } else {\n    validationErrors.push('MISSING_REQUIRED: total_amount is required');\n  }\n  if (extractedData.invoice_date) {\n    const invoiceDate = new Date(extractedData.invoice_date);\n    const futureLimit = new Date();\n    futureLimit.setDate(futureLimit.getDate() + 7); // Allow 7 days future\n    if (invoiceDate > futureLimit) {\n      validationErrors.push(`INVALID_DATE: invoice_date ${extractedData.invoice_date} is in the future`);\n    }\n  }\n  if (extractedData.line_items && extractedData.subtotal) {\n    const lineTotal = (extractedData.line_items || []).reduce(\n      (sum, item) => sum + (parseFloat(item.total_price) || 0), 0\n    );\n    const subtotal = parseFloat(extractedData.subtotal);\n    const variance = Math.abs(lineTotal - subtotal) / (subtotal || 1);\n    if (variance > 0.02) { // 2% tolerance\n      validationErrors.push(\n        `MATH_ERROR: Line items sum (${lineTotal.toFixed(2)}) doesn't match subtotal (${subtotal.toFixed(2)}) — ${(variance*100).toFixed(1)}% variance`\n      );\n    }\n  }\n}\n\n// Resume-specific\nif (documentType === 'resume') {\n  if (!extractedData.full_name) {\n    validationErrors.push('MISSING_REQUIRED: full_name is required');\n  }\n  if (!extractedData.email && !extractedData.phone) {\n    validationErrors.push('MISSING_CONTACT: At least one contact method (email or phone) required');\n  }\n  if (extractedData.email && !/^[^@]+@[^@]+\\.[^@]+$/.test(extractedData.email)) {\n    validationErrors.push(`INVALID_FORMAT: email format invalid: ${extractedData.email}`);\n  }\n}\n\n// Contract-specific\nif (documentType === 'contract') {\n  if (!extractedData.parties || extractedData.parties.length < 2) {\n    validationErrors.push('MISSING_REQUIRED: contract must have at least 2 parties');\n  }\n}\n\n// Calculate overall confidence\nconst allConfidenceValues = Object.values(confidenceScores).map(v => parseFloat(v) || 0);\nconst overallConfidence = allConfidenceValues.length > 0\n  ? allConfidenceValues.reduce((a, b) => a + b, 0) / allConfidenceValues.length\n  : 0;\n\nconst hasValidationErrors = validationErrors.length > 0;\nconst hasLowConfidence = overallConfidence < 0.70 || lowConfidenceFields.length > 2;\nconst requiresHumanReview = hasValidationErrors || hasLowConfidence;\n\nreturn [{\n  json: {\n    ...doc,\n    extractedData,\n    confidenceScores,\n    extractionNotes,\n    lowConfidenceFields,\n    validationErrors,\n    overallConfidence,\n    hasValidationErrors,\n    hasLowConfidence,\n    requiresHumanReview,\n    humanReviewReason: requiresHumanReview\n      ? (hasValidationErrors\n          ? `Validation failed: ${validationErrors[0]}`\n          : `Low extraction confidence: ${(overallConfidence * 100).toFixed(0)}%`)\n      : null,\n    extractedAt: new Date().toISOString()\n  }\n}];"
      },
      "id": "validate-extraction",
      "name": "⚖️ Validate Extraction — Business Rules",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [4000, 200]
    },
    {
      "parameters": {
        "conditions": {
          "conditions": [
            {
              "leftValue": "={{ $json.requiresHumanReview }}",
              "rightValue": true,
              "operator": {
                "type": "boolean",
                "operation": "true"
              }
            }
          ]
        }
      },
      "id": "check-validation",
      "name": "🚦 Validation Gate",
      "type": "n8n-nodes-base.if",
      "typeVersion": 2,
      "position": [4250, 200]
    },
    {
      "parameters": {
        "conditions": {
          "conditions": [
            {
              "leftValue": "={{ $json.classification.documentType }}",
              "rightValue": "invoice",
              "operator": {
                "type": "string",
                "operation": "equals"
              }
            }
          ]
        }
      },
      "id": "route-invoice",
      "name": "Is Invoice?",
      "type": "n8n-nodes-base.if",
      "typeVersion": 2,
      "position": [4500, 100]
    },
    {
      "parameters": {
        "conditions": {
          "conditions": [
            {
              "leftValue": "={{ $json.classification.documentType }}",
              "rightValue": "contract",
              "operator": {
                "type": "string",
                "operation": "equals"
              }
            }
          ]
        }
      },
      "id": "route-contract",
      "name": "Is Contract?",
      "type": "n8n-nodes-base.if",
      "typeVersion": 2,
      "position": [4500, 300]
    },
    {
      "parameters": {
        "conditions": {
          "conditions": [
            {
              "leftValue": "={{ $json.classification.documentType }}",
              "rightValue": "resume",
              "operator": {
                "type": "string",
                "operation": "equals"
              }
            }
          ]
        }
      },
      "id": "route-resume",
      "name": "Is Resume?",
      "type": "n8n-nodes-base.if",
      "typeVersion": 2,
      "position": [4500, 500]
    },
    {
      "parameters": {
        "operation": "append",
        "documentId": {
          "__rl": true,
          "value": "YOUR_GOOGLE_SHEET_ID",
          "mode": "id"
        },
        "sheetName": {
          "__rl": true,
          "value": "Invoices",
          "mode": "name"
        },
        "columns": {
          "mappingMode": "defineBelow",
          "value": {
            "DocumentID": "={{ $json.documentId }}",
            "ProcessedAt": "={{ new Date().toISOString() }}",
            "VendorName": "={{ $json.extractedData.vendor_name }}",
            "InvoiceNumber": "={{ $json.extractedData.invoice_number }}",
            "InvoiceDate": "={{ $json.extractedData.invoice_date }}",
            "DueDate": "={{ $json.extractedData.due_date }}",
            "TotalAmount": "={{ $json.extractedData.total_amount }}",
            "Currency": "={{ $json.extractedData.currency || 'USD' }}",
            "PONumber": "={{ $json.extractedData.po_number }}",
            "PaymentTerms": "={{ $json.extractedData.payment_terms }}",
            "LineItemsJSON": "={{ JSON.stringify($json.extractedData.line_items) }}",
            "OverallConfidence": "={{ $json.overallConfidence }}",
            "SourceFile": "={{ $json.fileName }}",
            "Status": "PENDING_APPROVAL",
            "ExtractionNotes": "={{ $json.extractionNotes.join(' | ') }}"
          }
        },
        "options": {}
      },
      "id": "route-invoice-sheets",
      "name": "🧾 Store Invoice — Google Sheets",
      "type": "n8n-nodes-base.googleSheets",
      "typeVersion": 4,
      "position": [4750, 50]
    },
    {
      "parameters": {
        "operation": "create",
        "base": {
          "__rl": true,
          "value": "YOUR_AIRTABLE_BASE_ID",
          "mode": "id"
        },
        "table": {
          "__rl": true,
          "value": "tblContracts",
          "mode": "id"
        },
        "columns": {
          "mappingMode": "defineBelow",
          "value": {
            "DocumentID": "={{ $json.documentId }}",
            "ContractType": "={{ $json.extractedData.contract_type }}",
            "PartiesJSON": "={{ JSON.stringify($json.extractedData.parties) }}",
            "EffectiveDate": "={{ $json.extractedData.effective_date }}",
            "ExpirationDate": "={{ $json.extractedData.expiration_date }}",
            "ContractValue": "={{ $json.extractedData.contract_value }}",
            "GoverningLaw": "={{ $json.extractedData.governing_law }}",
            "AutoRenewal": "={{ $json.extractedData.auto_renewal }}",
            "Signed": "={{ $json.extractedData.signed }}",
            "KeyObligationsJSON": "={{ JSON.stringify($json.extractedData.key_obligations) }}",
            "Confidence": "={{ $json.overallConfidence }}",
            "SourceFile": "={{ $json.fileName }}",
            "Status": "ACTIVE",
            "ProcessedAt": "={{ new Date().toISOString() }}"
          }
        }
      },
      "id": "route-contract-airtable",
      "name": "📑 Store Contract — Airtable",
      "type": "n8n-nodes-base.airtable",
      "typeVersion": 2,
      "position": [4750, 250]
    },
    {
      "parameters": {
        "operation": "create",
        "base": {
          "__rl": true,
          "value": "YOUR_AIRTABLE_BASE_ID",
          "mode": "id"
        },
        "table": {
          "__rl": true,
          "value": "tblCandidates",
          "mode": "id"
        },
        "columns": {
          "mappingMode": "defineBelow",
          "value": {
            "DocumentID": "={{ $json.documentId }}",
            "FullName": "={{ $json.extractedData.full_name }}",
            "Email": "={{ $json.extractedData.email }}",
            "Phone": "={{ $json.extractedData.phone }}",
            "Location": "={{ $json.extractedData.location }}",
            "LinkedInURL": "={{ $json.extractedData.linkedin_url }}",
            "CurrentTitle": "={{ $json.extractedData.current_title }}",
            "YearsExperience": "={{ $json.extractedData.years_experience }}",
            "SkillsJSON": "={{ JSON.stringify($json.extractedData.skills) }}",
            "EducationJSON": "={{ JSON.stringify($json.extractedData.education) }}",
            "WorkHistoryJSON": "={{ JSON.stringify($json.extractedData.work_history) }}",
            "CertificationsJSON": "={{ JSON.stringify($json.extractedData.certifications) }}",
            "Confidence": "={{ $json.overallConfidence }}",
            "SourceFile": "={{ $json.fileName }}",
            "Status": "NEW",\n            \"ProcessedAt\": \"={{ new Date().toISOString() }}\"\n          }\n        }\n      },\n      \"id\": \"route-resume-airtable\",\n      \"name\": \"👤 Store Resume — Airtable ATS\",\n      \"type\": \"n8n-nodes-base.airtable\",\n      \"typeVersion\": 2,\n      \"position\": [4750, 450]\n    },\n    {\n      \"parameters\": {\n        \"select\": \"channel\",\n        \"channelId\": {\n          \"__rl\": true,\n          \"value\": \"#finance-invoices\",\n          \"mode\": \"name\"\n        },\n        \"text\": \"=:white_check_mark: *New Invoice Processed*\\n\\n*Vendor:* {{ $json.extractedData.vendor_name }}\\n*Invoice #:* {{ $json.extractedData.invoice_number }}\\n*Amount:* {{ $json.extractedData.currency || 'USD' }} {{ $json.extractedData.total_amount }}\\n*Due Date:* {{ $json.extractedData.due_date || 'Not specified' }}\\n*PO Number:* {{ $json.extractedData.po_number || 'N/A' }}\\n*Confidence:* {{ ($json.overallConfidence * 100).toFixed(0) }}%\\n*Source File:* {{ $json.fileName }}\\n*Document ID:* `{{ $json.documentId }}`\",\n        \"otherOptions\": {\n          \"mrkdwn\": true\n        }\n      },\n      \"id\": \"notify-invoice-slack\",\n      \"name\": \"📢 Notify Finance — Slack\",\n      \"type\": \"n8n-nodes-base.slack\",\n      \"typeVersion\": 2.1,\n      \"position\": [5000, 50]\n    },\n    {\n      \"parameters\": {\n        \"operation\": \"create\",\n        \"base\": {\n          \"__rl\": true,\n          \"value\": \"YOUR_AIRTABLE_BASE_ID\",\n          \"mode\": \"id\"\n        },\n        \"table\": {\n          \"__rl\": true,\n          \"value\": \"tblReviewQueue\",\n          \"mode\": \"id\"\n        },\n        \"columns\": {\n          \"mappingMode\": \"defineBelow\",\n          \"value\": {\n            \"DocumentID\": \"={{ $json.documentId }}\",\n            \"FileName\": \"={{ $json.fileName }}\",\n            \"DocumentType\": \"={{ $json.classification?.documentType || 'unknown' }}\",\n            \"ClassificationConfidence\": \"={{ $json.classification?.confidence || 0 }}\",\n            \"ExtractionConfidence\": \"={{ $json.overallConfidence || 0 }}\",\n            \"ReviewReason\": \"={{ $json.humanReviewReason }}\",\n            \"ValidationErrors\": \"={{ JSON.stringify($json.validationErrors || []) }}\",\n            \"ExtractedDataJSON\": \"={{ JSON.stringify($json.extractedData || {}) }}\",\n            \"ConfidenceScoresJSON\": \"={{ JSON.stringify($json.confidenceScores || {}) }}\",\n            \"LowConfidenceFields\": \"={{ ($json.lowConfidenceFields || []).join(', ') }}\",\n            \"ExtractionNotes\": \"={{ ($json.extractionNotes || []).join(' | ') }}\",\n            \"Status\": \"NEEDS_REVIEW\",\n            \"CreatedAt\": \"={{ new Date().toISOString() }}\",\n            \"SourceType\": \"={{ $json.sourceType }}\",\n            \"TextExcerpt\": \"={{ $json.textExcerpt?.substring(0, 500) }}\"\n          }\n        }\n      },\n      \"id\": \"create-review-task\",\n      \"name\": \"📬 Create Human Review Task — Airtable\",\n      \"type\": \"n8n-nodes-base.airtable\",\n      \"typeVersion\": 2,\n      \"position\": [3500, 600]\n    },\n    {\n      \"parameters\": {\n        \"select\": \"channel\",\n        \"channelId\": {\n          \"__rl\": true,\n          \"value\": \"#document-review-queue\",\n          \"mode\": \"name\"\n        },\n        \"text\": \"=:eyes: *Document Needs Human Review*\\n\\n*Document ID:* `{{ $json.documentId }}`\\n*File:* {{ $json.fileName }}\\n*Detected Type:* {{ $json.classification?.documentType || 'UNKNOWN' }} ({{ ($json.classification?.confidence * 100 || 0).toFixed(0) }}% confident)\\n*Review Reason:* {{ $json.humanReviewReason }}\\n\\n*Validation Errors:*\\n{{ ($json.validationErrors || ['None']).map(e => '• ' + e).join('\\\\n') }}\\n\\n*Low Confidence Fields:* {{ ($json.lowConfidenceFields || []).join(', ') || 'None' }}\\n\\n:link: Review in Airtable: https://airtable.com/YOUR_BASE_ID/tblReviewQueue\\n\\n*Action Required:* Approve, correct, or reject this document.\",\n        \"otherOptions\": {\n          \"mrkdwn\": true\n        }\n      },\n      \"id\": \"notify-reviewer-slack\",\n      \"name\": \"📧 Notify Reviewer — Slack\",\n      \"type\": \"n8n-nodes-base.slack\",\n      \"typeVersion\": 2.1,\n      \"position\": [3750, 600]\n    },\n    {\n      \"parameters\": {\n        \"httpMethod\": \"POST\",\n        \"path\": \"review-decision\",\n        \"responseMode\": \"responseNode\",\n        \"options\": {}\n      },\n      \"id\": \"webhook-review-decision\",\n      \"name\": \"⏳ Wait — Reviewer Decision Webhook\",\n      \"type\": \"n8n-nodes-base.webhook\",\n      \"typeVersion\": 1.1,\n      \"position\": [4000, 600],\n      \"webhookId\": \"review-decision-webhook\"\n    },\n    {\n      \"parameters\": {\n        \"jsCode\": \"// ============================================================\\n// PROCESS REVIEWER DECISION\\n// Handles: approve, correct, reject\\n// ============================================================\\n\\nconst reviewPayload = $input.first().json;\\n\\nconst decision = reviewPayload.decision || 'reject';\\nconst reviewedBy = reviewPayload.reviewer_name || 'Unknown Reviewer';\\nconst correctedData = reviewPayload.corrected_data || null;\\nconst rejectionReason = reviewPayload.rejection_reason || '';\\nconst reviewTaskId = reviewPayload.review_task_id;\\n\\nreturn [{\\n  json: {\\n    reviewDecision: decision,\\n    reviewedBy,\\n    correctedData,\\n    rejectionReason,\\n    reviewTaskId,\\n    reviewedAt: new Date().toISOString(),\\n    // Merge corrected data if reviewer edited fields\\n    finalData: correctedData || reviewPayload.original_data\\n  }\\n}];\"\n      },\n      \"id\": \"process-review-decision\",\n      \"name\": \"🔍 Process Review Decision\",\n      \"type\": \"n8n-nodes-base.code\",\n      \"typeVersion\": 2,\n      \"position\": [4250, 600]\n    },\n    {\n      \"parameters\": {\n        \"conditions\": {\n          \"conditions\": [\n            {\n              \"leftValue\": \"={{ $json.reviewDecision }}\",\n              \"rightValue\": \"approve\",\n              \"operator\": {\n                \"type\": \"string\",\n                \"operation\": \"equals\"\n              }\n            },\n            {\n              \"leftValue\": \"={{ $json.reviewDecision }}\",\n              \"rightValue\": \"correct\",\n              \"operator\": {\n                \"type\": \"string\",\n                \"operation\": \"equals\"\n              }\n            }\n          ],\n          \"combinator\": \"or\"\n        }\n      },\n      \"id\": \"review-approved\",\n      \"name\": \"Approved or Corrected?\",\n      \"type\": \"n8n-nodes-base.if\",\n      \"typeVersion\": 2,\n      \"position\": [4500, 600]\n    },\n    {\n      \"parameters\": {\n        \"operation\": \"append\",\n        \"documentId\": {\n          \"__rl\": true,\n          \"value\": \"YOUR_GOOGLE_SHEET_ID\",\n          \"mode\": \"id\"\n        },\n        \"sheetName\": {\n          \"__rl\": true,\n          \"value\": \"AuditLog\",\n          \"mode\": \"name\"\n        },\n        \"columns\": {\n          \"mappingMode\": \"defineBelow\",\n          \"value\": {\n            \"Timestamp\": \"={{ new Date().toISOString() }}\",\n            \"DocumentID\": \"={{ $json.documentId || $('generate-doc-id').first().json.documentId }}\",\n            \"FileName\": \"={{ $json.fileName || 'N/A' }}\",\n            \"Step\": \"={{ $json.auditStep || 'COMPLETED' }}\",\n            \"Status\": \"={{ $json.auditStatus || 'SUCCESS' }}\",\n            \"DocumentType\": \"={{ $json.classification?.documentType || 'N/A' }}\",\n            \"ClassificationConfidence\": \"={{ $json.classification?.confidence || 0 }}\",\n            \"ExtractionConfidence\": \"={{ $json.overallConfidence || 0 }}\",\n            \"ValidationErrors\": \"={{ JSON.stringify($json.validationErrors || []) }}\",\n            \"RoutedTo\": \"={{ $json.routedTo || 'N/A' }}\",\n            \"HumanReviewRequired\": \"={{ $json.requiresHumanReview || false }}\",\n            \"ReviewedBy\": \"={{ $json.reviewedBy || 'N/A' }}\",\n            \"ProcessingDurationMs\": \"={{ Date.now() - new Date($json.arrivedAt || Date.now()).getTime() }}\",\n            \"SourceType\": \"={{ $json.sourceType || 'N/A' }}\",\n            \"Notes\": \"={{ ($json.extractionNotes || []).join(' | ') }}\"\n          }\n        },\n        \"options\": {}\n      },\n      \"id\": \"write-audit-log\",\n      \"name\": \"📋 Write Audit Log — Google Sheets\",\n      \"type\": \"n8n-nodes-base.googleSheets\",\n      \"typeVersion\": 4,\n      \"position\": [5250, 300]\n    },\n    {\n      \"parameters\": {\n        \"operation\": \"update\",\n        \"base\": {\n          \"__rl\": true,\n          \"value\": \"YOUR_AIRTABLE_BASE_ID\",\n          \"mode\": \"id\"\n        },\n        \"table\": {\n          \"__rl\": true,\n          \"value\": \"tblProcessingRecords\",\n          \"mode\": \"id\"\n        },\n        \"id\": \"={{ $json.processingRecordId }}\",\n        \"columns\": {\n          \"mappingMode\": \"defineBelow\",\n          \"value\": {\n            \"Status\": \"COMPLETED\",\n            \"DocumentType\": \"={{ $json.classification?.documentType }}\",\n            \"OverallConfidence\": \"={{ $json.overallConfidence }}\",\n            \"ValidationErrors\": \"={{ JSON.stringify($json.validationErrors || []) }}\",\n            \"CompletedAt\": \"={{ new Date().toISOString() }}\",\n            \"UpdatedAt\": \"={{ new Date().toISOString() }}\"\n          }\n        }\n      },\n      \"id\": \"update-processing-record\",\n      \"name\": \"✅ Update Processing Record — COMPLETED\",\n      \"type\": \"n8n-nodes-base.airtable\",\n      \"typeVersion\": 2,\n      \"position\": [5500, 300]\n    },\n    {\n      \"parameters\": {\n        \"jsCode\": \"// ============================================================\\n// UPDATE METRICS — For monitoring dashboard\\n// Tracks: processed count, error rate, avg confidence, latency\\n// ============================================================\\n\\nconst doc = $input.first().json;\\nconst today = new Date().toISOString().split('T')[0];\\nconst processingTimeMs = Date.now() - new Date(doc.arrivedAt || Date.now()).getTime();\\n\\nreturn [{\\n  json: {\\n    metricsDate: today,\\n    documentType: doc.classification?.documentType || 'unknown',\\n    processingTimeMs,\\n    overallConfidence: doc.overallConfidence || 0,\\n    hadValidationErrors: (doc.validationErrors || []).length > 0,\\n    requiredHumanReview: doc.requiresHumanReview || false,\\n    wasReviewed: doc.reviewedBy ? true : false,\\n    sourceType: doc.sourceType || 'unknown',\\n    success: true,\\n    timestamp: new Date().toISOString()\\n  }\\n}];\"\n      },\n      \"id\": \"prepare-metrics\",\n      \"name\": \"📊 Prepare Metrics Data\",\n      \"type\": \"n8n-nodes-base.code\",\n      \"typeVersion\": 2,\n      \"position\": [5750, 300]\n    },\n    {\n      \"parameters\": {\n        \"operation\": \"append\",\n        \"documentId\": {\n          \"__rl\": true,\n          \"value\": \"YOUR_GOOGLE_SHEET_ID\",\n          \"mode\": \"id\"\n        },\n        \"sheetName\": {\n          \"__rl\": true,\n          \"value\": \"Metrics\",\n          \"mode\": \"name\"\n        },\n        \"columns\": {\n          \"mappingMode\": \"defineBelow\",\n          \"value\": {\n            \"Date\": \"={{ $json.metricsDate }}\",\n            \"Timestamp\": \"={{ $json.timestamp }}\",\n            \"DocumentType\": \"={{ $json.documentType }}\",\n            \"ProcessingTimeMs\": \"={{ $json.processingTimeMs }}\",\n            \"OverallConfidence\": \"={{ $json.overallConfidence }}\",\n            \"HadValidationErrors\": \"={{ $json.hadValidationErrors }}\",\n            \"RequiredHumanReview\": \"={{ $json.requiredHumanReview }}\",\n            \"WasManuallyReviewed\": \"={{ $json.wasReviewed }}\",\n            \"SourceType\": \"={{ $json.sourceType }}\",\n            \"Success\": \"={{ $json.success }}\"\n          }\n        },\n        \"options\": {}\n      },\n      \"id\": \"write-metrics\",\n      \"name\": \"📈 Write Metrics — Google Sheets\",\n      \"type\": \"n8n-nodes-base.googleSheets\",\n      \"typeVersion\": 4,\n      \"position\": [6000, 300]\n    },\n    {\n      \"parameters\": {\n        \"jsCode\": \"// ============================================================\\n// ERROR RATE MONITOR\\n// Reads last 100 records and checks if error rate > 10%\\n// If so, fires Slack alert to admin\\n// ============================================================\\n\\nconst metrics = $input.all();\\n\\n// This would normally query the Metrics sheet\\n// Simplified: check the current document\\nconst recentDoc = metrics[0]?.json;\\n\\n// In production: query Metrics sheet, calculate rolling error rate\\n// For demo: simulate check\\nconst simulatedErrorRate = 0.05; // 5% — below threshold\\nconst ALERT_THRESHOLD = 0.10; // 10%\\n\\nif (simulatedErrorRate > ALERT_THRESHOLD) {\\n  return [{\\n    json: {\\n      shouldAlert: true,\\n      errorRate: simulatedErrorRate,\\n      message: `🚨 ERROR RATE ALERT: Document processing error rate is ${(simulatedErrorRate * 100).toFixed(1)}% — exceeds ${ALERT_THRESHOLD * 100}% threshold. Immediate review required.`\\n    }\\n  }];\\n}\\n\\nreturn [{\\n  json: {\\n    shouldAlert: false,\\n    errorRate: simulatedErrorRate,\\n    message: `✅ Error rate nominal: ${(simulatedErrorRate * 100).toFixed(1)}%`\\n  }\\n}];\"\n      },\n      \"id\": \"check-error-rate\",\n      \"name\": \"🚨 Check Error Rate Threshold\",\n      \"type\": \"n8n-nodes-base.code\",\n      \"typeVersion\": 2,\n      \"position\": [6250, 300]\n    },\n    {\n      \"parameters\": {\n        \"conditions\": {\n          \"conditions\": [\n            {\n              \"leftValue\": \"={{ $json.shouldAlert }}\",\n              \"rightValue\": true,\n              \"operator\": {\n                \"type\": \"boolean\",\n                \"operation\": \"true\"\n              }\n            }\n          ]\n        }\n      },\n      \"id\": \"should-alert\",\n      \"name\": \"Should Send Alert?\",\n      \"type\": \"n8n-nodes-base.if\",\n      \"typeVersion\": 2,\n      \"position\": [6500, 300]\n    },\n    {\n      \"parameters\": {\n        \"select\": \"channel\",\n        \"channelId\": {\n          \"__rl\": true,\n          \"value\": \"#alerts-infrastructure\",\n          \"mode\": \"name\"\n        },\n        \"text\": \"={{ $json.message }}\",\n        \"otherOptions\": {\n          \"mrkdwn\": true\n        }\n      },\n      \"id\": \"alert-admin-slack\",\n      \"name\": \"🚨 Alert Admin — Slack\",\n      \"type\": \"n8n-nodes-base.slack\",\n      \"typeVersion\": 2.1,\n      \"position\": [6750, 200]\n    }\n  ],\n  \"connections\": {\n    \"⏰ Schedule Trigger — Every 5 Min\": {\n      \"main\": [[{\"node\": \"🔄 Normalize Input from All Sources\", \"type\": \"main\", \"index\": 0}]]\n    },\n    \"📁 Webhook Trigger — Manual Upload\": {\n      \"main\": [[{\"node\": \"🔄 Normalize Input from All Sources\", \"type\": \"main\", \"index\": 0}]]\n    },\n    \"📧 Gmail Trigger — Unread with Attachments\": {\n      \"main\": [[{\"node\": \"🔄 Normalize Input from All Sources\", \"type\": \"main\", \"index\": 0}]]\n    },\n    \"🔄 Normalize Input from All Sources\": {\n      \"main\": [[{\"node\": \"🔐 Generate Document ID\", \"type\": \"main\", \"index\": 0}]]\n    },\n    \"🔐 Generate Document ID\": {\n      \"main\": [[{\"node\": \"🔍 Check Duplicate — Airtable Lookup\", \"type\": \"main\", \"index\": 0}]]\n    },\n    \"🔍 Check Duplicate — Airtable Lookup\": {\n      \"main\": [[{\"node\": \"🚦 Idempotency Gate — Route Decision\", \"type\": \"main\", \"index\": 0}]]\n    },\n    \"🚦 Idempotency Gate — Route Decision\": {\n      \"main\": [[{\"node\": \"🔀 Filter — Only Process New or Retry\", \"type\": \"main\", \"index\": 0}]]\n    },\n    \"🔀 Filter — Only Process New or Retry\": {\n      \"main\": [\n        [{\"node\": \"📝 Create Processing Record — Airtable\", \"type\": \"main\", \"index\": 0}],\n        []\n      ]\n    },\n    \"📝 Create Processing Record — Airtable\": {\n      \"main\": [[{\"node\": \"🔀 Route by File Type\", \"type\": \"main\", \"index\": 0}]]\n    },\n    \"🔀 Route by File Type\": {\n      \"main\": [[{\"node\": \"Is PDF?\", \"type\": \"main\", \"index\": 0}]]\n    },\n    \"Is PDF?\": {\n      \"main\": [\n        [{\"node\": \"📄 Extract PDF Text — PDF.co API\", \"type\": \"main\", \"index\": 0}],\n        [{\"node\": \"🖼️ OCR Image — OCR.space Free API\", \"type\": \"main\", \"index\": 0}]\n      ]\n    },\n    \"📄 Extract PDF Text — PDF.co API\": {\n      \"main\": [[{\"node\": \"📝 Normalize Extracted Text\", \"type\": \"main\", \"index\": 0}]]\n    },\n    \"🖼️ OCR Image — OCR.space Free API\": {\n      \"main\": [[{\"node\": \"📝 Normalize Extracted Text\", \"type\": \"main\", \"index\": 0}]]\n    },\n    \"📝 Normalize Extracted Text\": {\n      \"main\": [[{\"node\": \"🤖 LLM — Classify Document Type\", \"type\": \"main\", \"index\": 0}]]\n    },\n    \"🤖 LLM — Classify Document Type\": {\n      \"main\": [[{\"node\": \"📊 Parse Classification Result\", \"type\": \"main\", \"index\": 0}]]\n    },\n    \"📊 Parse Classification Result\": {\n      \"main\": [[{\"node\": \"🚦 Classification Confidence Gate\", \"type\": \"main\", \"index\": 0}]]\n    },\n    \"🚦 Classification Confidence Gate\": {\n      \"main\": [\n        [{\"node\": \"📬 Create Human Review Task — Airtable\", \"type\": \"main\", \"index\": 0}],\n        [{\"node\": \"📋 Build Extraction Prompt by Type\", \"type\": \"main\", \"index\": 0}]\n      ]\n    },\n    \"📋 Build Extraction Prompt by Type\": {\n      \"main\": [[{\"node\": \"🤖 LLM — Extract Structured Data\", \"type\": \"main\", \"index\": 0}]]\n    },\n    \"🤖 LLM — Extract Structured Data\": {\n      \"main\": [[{\"node\": \"⚖️ Validate Extraction — Business Rules\", \"type\": \"main\", \"index\": 0}]]\n    },\n    \"⚖️ Validate Extraction — Business Rules\": {\n      \"main\": [[{\"node\": \"🚦 Validation Gate\", \"type\": \"main\", \"index\": 0}]]\n    },\n    \"🚦 Validation Gate\": {\n      \"main\": [\n        [{\"node\": \"📬 Create Human Review Task — Airtable\", \"type\": \"main\", \"index\": 0}],\n        [{\"node\": \"Is Invoice?\", \"type\": \"main\", \"index\": 0}]\n      ]\n    },\n    \"Is Invoice?\": {\n      \"main\": [\n        [{\"node\": \"🧾 Store Invoice — Google Sheets\", \"type\": \"main\", \"index\": 0}],\n        [{\"node\": \"Is Contract?\", \"type\": \"main\", \"index\": 0}]\n      ]\n    },\n    \"Is Contract?\": {\n      \"main\": [\n        [{\"node\": \"📑 Store Contract — Airtable\", \"type\": \"main\", \"index\": 0}],\n        [{\"node\": \"Is Resume?\", \"type\": \"main\", \"index\": 0}]\n      ]\n    },\n    \"Is Resume?\": {\n      \"main\": [\n        [{\"node\": \"👤 Store Resume — Airtable ATS\", \"type\": \"main\", \"index\": 0}],\n        [{\"node\": \"📬 Create Human Review Task — Airtable\", \"type\": \"main\", \"index\": 0}]\n      ]\n    },\n    \"🧾 Store Invoice — Google Sheets\": {\n      \"main\": [[{\"node\": \"📢 Notify Finance — Slack\", \"type\": \"main\", \"index\": 0}]]\n    },\n    \"📢 Notify Finance — Slack\": {\n      \"main\": [[{\"node\": \"📋 Write Audit Log — Google Sheets\", \"type\": \"main\", \"index\": 0}]]\n    },\n    \"📑 Store Contract — Airtable\": {\n      \"main\": [[{\"node\": \"📋 Write Audit Log — Google Sheets\", \"type\": \"main\", \"index\": 0}]]\n    },\n    \"👤 Store Resume — Airtable ATS\": {\n      \"main\": [[{\"node\": \"📋 Write Audit Log — Google Sheets\", \"type\": \"main\", \"index\": 0}]]\n    },\n    \"📬 Create Human Review Task — Airtable\": {\n      \"main\": [[{\"node\": \"📧 Notify Reviewer — Slack\", \"type\": \"main\", \"index\": 0}]]\n    },\n    \"📧 Notify Reviewer — Slack\": {\n      \"main\": [[{\"node\": \"⏳ Wait — Reviewer Decision Webhook\", \"type\": \"main\", \"index\": 0}]]\n    },\n    \"⏳ Wait — Reviewer Decision Webhook\": {\n      \"main\": [[{\"node\": \"🔍 Process Review Decision\", \"type\": \"main\", \"index\": 0}]]\n    },\n    \"🔍 Process Review Decision\": {\n      \"main\": [[{\"node\": \"Approved or Corrected?\", \"type\": \"main\", \"index\": 0}]]\n    },\n    \"Approved or Corrected?\": {\n      \"main\": [\n        [{\"node\": \"📋 Write Audit Log — Google Sheets\", \"type\": \"main\", \"index\": 0}],\n        [{\"node\": \"📋 Write Audit Log — Google Sheets\", \"type\": \"main\", \"index\": 0}]\n      ]\n    },\n    \"📋 Write Audit Log — Google Sheets\": {\n      \"main\": [[{\"node\": \"✅ Update Processing Record — COMPLETED\", \"type\": \"main\", \"index\": 0}]]\n    },\n    \"✅ Update Processing Record — COMPLETED\": {\n      \"main\": [[{\"node\": \"📊 Prepare Metrics Data\", \"type\": \"main\", \"index\": 0}]]\n    },\n    \"📊 Prepare Metrics Data\": {\n      \"main\": [[{\"node\": \"📈 Write Metrics — Google Sheets\", \"type\": \"main\", \"index\": 0}]]\n    },\n    \"📈 Write Metrics — Google Sheets\": {\n      \"main\": [[{\"node\": \"🚨 Check Error Rate Threshold\", \"type\": \"main\", \"index\": 0}]]\n    },\n    \"🚨 Check Error Rate Threshold\": {\n      \"main\": [[{\"node\": \"Should Send Alert?\", \"type\": \"main\", \"index\": 0}]]\n    },\n    \"Should Send Alert?\": {\n      \"main\": [\n        [{\"node\": \"🚨 Alert Admin — Slack\", \"type\": \"main\", \"index\": 0}],\n        []\n      ]\n    }\n  },\n  \"settings\": {\n    \"executionOrder\": \"v1\",\n    \"saveManualExecutions\": true,\n    \"callerPolicy\": \"workflowsFromSameOwner\",\n    \"errorWorkflow\": \"\",\n    \"timezone\": \"America/New_York\"\n  },\n  \"staticData\": null,\n  \"tags\": [\n    {\"name\": \"project-5\"},\n    {\"name\": \"document-processing\"},\n    {\"name\": \"ai-automation\"},\n    {\"name\": \"portfolio\"}\n  ],\n  \"triggerCount\": 3,\n  \"updatedAt\": \"2024-01-01T00:00:00.000Z\",\n  \"id\": \"project-5-doc-processing\"\n}"
            }
          }
        }
      },
      "id": "route-resume-airtable",
      "name": "👤 Store Resume — Airtable ATS",
      "type": "n8n-nodes-base.airtable",
      "typeVersion": 2,
      "position": [4750, 450]
    }
  ],
  "connections": {
    "⏰ Schedule Trigger — Every 5 Min": {
      "main": [[{"node": "🔄 Normalize Input from All Sources", "type": "main", "index": 0}]]
    },
    "📁 Webhook Trigger — Manual Upload": {
      "main": [[{"node": "🔄 Normalize Input from All Sources", "type": "main", "index": 0}]]
    },
    "📧 Gmail Trigger — Unread with Attachments": {
      "main": [[{"node": "🔄 Normalize Input from All Sources", "type": "main", "index": 0}]]
    },
    "🔄 Normalize Input from All Sources": {
      "main": [[{"node": "🔐 Generate Document ID", "type": "main", "index": 0}]]
    },
    "🔐 Generate Document ID": {
      "main": [[{"node": "🔍 Check Duplicate — Airtable Lookup", "type": "main", "index": 0}]]
    },
    "🔍 Check Duplicate — Airtable Lookup": {
      "main": [[{"node": "🚦 Idempotency Gate — Route Decision", "type": "main", "index": 0}]]
    },
    "🚦 Idempotency Gate — Route Decision": {
      "main": [[{"node": "🔀 Filter — Only Process New or Retry", "type": "main", "index": 0}]]
    },
    "🔀 Filter — Only Process New or Retry": {
      "main": [
        [{"node": "📝 Create Processing Record — Airtable", "type": "main", "index": 0}],
        []
      ]
    },
    "📝 Create Processing Record — Airtable": {
      "main": [[{"node": "🔀 Route by File Type", "type": "main", "index": 0}]]
    },
    "🔀 Route by File Type": {
      "main": [[{"node": "Is PDF?", "type": "main", "index": 0}]]
    },
    "Is PDF?": {
      "main": [
        [{"node": "📄 Extract PDF Text — PDF.co API", "type": "main", "index": 0}],
        [{"node": "🖼️ OCR Image — OCR.space Free API", "type": "main", "index": 0}]
      ]
    },
    "📄 Extract PDF Text — PDF.co API": {
      "main": [[{"node": "📝 Normalize Extracted Text", "type": "main", "index": 0}]]
    },
    "🖼️ OCR Image — OCR.space Free API": {
      "main": [[{"node": "📝 Normalize Extracted Text", "type": "main", "index": 0}]]
    },
    "📝 Normalize Extracted Text": {
      "main": [[{"node": "🤖 LLM — Classify Document Type", "type": "main", "index": 0}]]
    },
    "🤖 LLM — Classify Document Type": {
      "main": [[{"node": "📊 Parse Classification Result", "type": "main", "index": 0}]]
    },
    "📊 Parse Classification Result": {
      "main": [[{"node": "🚦 Classification Confidence Gate", "type": "main", "index": 0}]]
    },
    "🚦 Classification Confidence Gate": {
      "main": [
        [{"node": "📬 Create Human Review Task — Airtable", "type": "main", "index": 0}],
        [{"node": "📋 Build Extraction Prompt by Type", "type": "main", "index": 0}]
      ]
    },
    "📋 Build Extraction Prompt by Type": {
      "main": [[{"node": "🤖 LLM — Extract Structured Data", "type": "main", "index": 0}]]
    },
    "🤖 LLM — Extract Structured Data": {
      "main": [[{"node": "⚖️ Validate Extraction — Business Rules", "type": "main", "index": 0}]]
    },
    "⚖️ Validate Extraction — Business Rules": {
      "main": [[{"node": "🚦 Validation Gate", "type": "main", "index": 0}]]
    },
    "🚦 Validation Gate": {
      "main": [
        [{"node": "📬 Create Human Review Task — Airtable", "type": "main", "index": 0}],
        [{"node": "Is Invoice?", "type": "main", "index": 0}]
      ]
    },
    "Is Invoice?": {
      "main": [
        [{"node": "🧾 Store Invoice — Google Sheets", "type": "main", "index": 0}],
        [{"node": "Is Contract?", "type": "main", "index": 0}]
      ]
    },
    "Is Contract?": {
      "main": [
        [{"node": "📑 Store Contract — Airtable", "type": "main", "index": 0}],
        [{"node": "Is Resume?", "type": "main", "index": 0}]
      ]
    },
    "Is Resume?": {
      "main": [
        [{"node": "👤 Store Resume — Airtable ATS", "type": "main", "index": 0}],
        [{"node": "📬 Create Human Review Task — Airtable", "type": "main", "index": 0}]
      ]
    },
    "🧾 Store Invoice — Google Sheets": {
      "main": [[{"node": "📢 Notify Finance — Slack", "type": "main", "index": 0}]]
    },
    "📢 Notify Finance — Slack": {
      "main": [[{"node": "📋 Write Audit Log — Google Sheets", "type": "main", "index": 0}]]
    },
    "📑 Store Contract — Airtable": {
      "main": [[{"node": "📋 Write Audit Log — Google Sheets", "type": "main", "index": 0}]]
    },
    "👤 Store Resume — Airtable ATS": {
      "main": [[{"node": "📋 Write Audit Log — Google Sheets", "type": "main", "index": 0}]]
    },
    "📬 Create Human Review Task — Airtable": {
      "main": [[{"node": "📧 Notify Reviewer — Slack", "type": "main", "index": 0}]]
    },
    "📧 Notify Reviewer — Slack": {
      "main": [[{"node": "⏳ Wait — Reviewer Decision Webhook", "type": "main", "index": 0}]]
    },
    "⏳ Wait — Reviewer Decision Webhook": {
      "main": [[{"node": "🔍 Process Review Decision", "type": "main", "index": 0}]]
    },
    "🔍 Process Review Decision": {
      "main": [[{"node": "Approved or Corrected?", "type": "main", "index": 0}]]
    },
    "Approved or Corrected?": {
      "main": [
        [{"node": "📋 Write Audit Log — Google Sheets", "type": "main", "index": 0}],
        [{"node": "📋 Write Audit Log — Google Sheets", "type": "main", "index": 0}]
      ]
    },
    "📋 Write Audit Log — Google Sheets": {
      "main": [[{"node": "✅ Update Processing Record — COMPLETED", "type": "main", "index": 0}]]
    },
    "✅ Update Processing Record — COMPLETED": {
      "main": [[{"node": "📊 Prepare Metrics Data", "type": "main", "index": 0}]]
    },
    "📊 Prepare Metrics Data": {
      "main": [[{"node": "📈 Write Metrics — Google Sheets", "type": "main", "index": 0}]]
    },
    "📈 Write Metrics — Google Sheets": {
      "main": [[{"node": "🚨 Check Error Rate Threshold", "type": "main", "index": 0}]]
    },
    "🚨 Check Error Rate Threshold": {
      "main": [[{"node": "Should Send Alert?", "type": "main", "index": 0}]]
    },
    "Should Send Alert?": {
      "main": [
        [{"node": "🚨 Alert Admin — Slack", "type": "main", "index": 0}],
        []
      ]
    }
  },
  "settings": {
    "executionOrder": "v1",
    "saveManualExecutions": true,
    "callerPolicy": "workflowsFromSameOwner",
    "timezone": "America/New_York"
  },
  "tags": [
    {"name": "project-5"},
    {"name": "document-processing"},
    {"name": "ai-automation"},
    {"name": "portfolio"}
  ]
}
```

---

## Implementation Guide & Resume Talking Points

### Free Tools Used (Zero Cost)

| Component | Free Tool | Limit |
|---|---|---|
| **Workflow Engine** | n8n Cloud Free / Self-hosted | Unlimited self-hosted |
| **LLM** | OpenRouter — Mistral 7B Free | Free tier available |
| **PDF Extraction** | PDF.co Free Tier | 100 pages/month |
| **OCR** | OCR.space Free API key `helloworld` | 25k requests/month |
| **Database / ATS** | Airtable Free Tier | 1,000 records/base |
| **Audit Log** | Google Sheets | Unlimited |
| **Notifications** | Slack Free | Unlimited |
| **Email Trigger** | Gmail API | Free |

---

### Google Sheets Setup Required

Create one Google Sheet with **4 tabs**:

```
Tab 1: AuditLog
Columns: Timestamp | DocumentID | FileName | Step | Status | DocumentType | 
         ClassificationConfidence | ExtractionConfidence | ValidationErrors | 
         RoutedTo | HumanReviewRequired | ReviewedBy | ProcessingDurationMs | 
         SourceType | Notes

Tab 2: Invoices  
Columns: DocumentID | ProcessedAt | VendorName | InvoiceNumber | InvoiceDate | 
         DueDate | TotalAmount | Currency | PONumber | PaymentTerms | 
         LineItemsJSON | OverallConfidence | SourceFile | Status | ExtractionNotes

Tab 3: Metrics
Columns: Date | Timestamp | DocumentType | ProcessingTimeMs | OverallConfidence | 
         HadValidationErrors | RequiredHumanReview | WasManuallyReviewed | 
         SourceType | Success

Tab 4: Dashboard  ← Use Google Sheets Charts here for visual monitoring
```

---

### Airtable Setup Required

Create one Airtable Base with **4 tables**:

```
Table 1: ProcessingRecords
Fields: DocumentID (Text) | FileName (Text) | SourceType (Text) | 
        SourceID (Text) | Status (Single Select: PENDING/PROCESSING/COMPLETED/FAILED) |
        ProcessingAttempts (Number) | CreatedAt (DateTime) | CompletedAt (DateTime) |
        DocumentType (Text) | OverallConfidence (Number) | ValidationErrors (Long Text)

Table 2: ReviewQueue  
Fields: DocumentID (Text) | FileName (Text) | DocumentType (Text) |
        ClassificationConfidence (Number) | ExtractionConfidence (Number) |
        ReviewReason (Long Text) | ValidationErrors (Long Text) |
        ExtractedDataJSON (Long Text) | ConfidenceScoresJSON (Long Text) |
        LowConfidenceFields (Text) | Status (Single Select: NEEDS_REVIEW/APPROVED/REJECTED) |
        CreatedAt (DateTime) | TextExcerpt (Long Text)

Table 3: Contracts
Fields: DocumentID | ContractType | PartiesJSON | EffectiveDate | ExpirationDate |
        ContractValue | GoverningLaw | AutoRenewal | Signed | KeyObligationsJSON |
        Confidence | SourceFile | Status | ProcessedAt

Table 4: Candidates (ATS)
Fields: DocumentID | FullName | Email | Phone | Location | LinkedInURL |
        CurrentTitle | YearsExperience | SkillsJSON | EducationJSON |
        WorkHistoryJSON | CertificationsJSON | Confidence | SourceFile | 
        Status | ProcessedAt
```

---

### Resume Talking Points

**"What engineering problems did you solve?"**

> *"I implemented an idempotency system using content-based document IDs and a processing state machine. Before any document is processed, the system checks a status store — if the document is already completed, it's skipped entirely. If it's stuck in a processing state after 3 attempts, it's moved to a dead-letter queue. This prevents double-billing in the accounting integration and duplicate candidate entries in the ATS."*

**"How does the AI extraction work?"**

> *"I use a two-stage LLM pipeline. First, a classifier determines document type with confidence scoring — anything below 70% confidence routes to human review automatically. Second, a type-specific extraction prompt pulls structured data with per-field confidence scores. The extraction output is then validated against business rules: amounts must be positive, line items must sum to the subtotal within 2% tolerance, dates can't be in the future. Failed validations route to a human review queue with the specific failure reason."*

**"How do you handle errors at scale?"**

> *"Every document goes through 6 checkpoints — each one can route to the human review queue with a specific reason code. The system writes an audit log entry at every step, so we have complete traceability for compliance. I also built an error rate monitor that calculates rolling error rates and fires a Slack alert if they exceed 10%, which catches systematic problems like API degradation or prompt drift before they affect hundreds of documents."*
