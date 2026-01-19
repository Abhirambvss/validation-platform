# Feed Onboarding & Field Mapping Guide

This document explains how to onboard new feeds with varying structures (XML, REST API, Files) without code changes.

---

## The Core Problem

Each of your 120+ feeds has a different structure:

| Feed Type | Example Fields | Structure |
|-----------|---------------|-----------|
| Exchange Email | `from`, `to`, `subject`, `body`, `sentDateTime` | REST API (JSON) |
| Teams Chat | `sender`, `content`, `chatId`, `timestamp` | REST API (JSON) |
| Bloomberg Chat | `<Conversation>`, `<Participant>`, `<Message>` | XML |
| Symphony | `messageId`, `streamId`, `attachments` | REST API |
| Voice Recording | `callId`, `participants`, `duration`, `recordingUrl` | Zipped Files |

**Solution**: Configuration-driven field mapping to a **Canonical Data Model (CDM)**.

---

## How It Works

```mermaid
flowchart LR
    subgraph Sources["Diverse Source Formats"]
        XML["XML Feed\n&lt;Message&gt;\n  &lt;Sender&gt;..."]
        JSON["REST API\n{from: ..., to: ...}"]
        CSV["File Feed\nSender,Recipient,..."]
    end
    
    subgraph Config["Field Mapping Config"]
        Mapping["JSONPath / XPath\nExpressions"]
    end
    
    subgraph CDM["Canonical Data Model"]
        Standard["Unified Structure\n• recordId\n• sender\n• recipients\n• content\n• timestamp"]
    end
    
    Sources --> Config
    Config --> CDM
```

---

## Field Mapping Configuration

When onboarding a new feed, you define **how to extract each field** using:

| Source Type | Extraction Method | Example |
|-------------|-------------------|---------|
| REST API (JSON) | **JSONPath** | `$.messages[*].from.emailAddress` |
| XML | **XPath** | `//Message/Sender/Email/text()` |
| CSV/Delimited | **Column Index/Name** | `column:3` or `header:SenderEmail` |

### Complete Feed Configuration Template

```json
{
  "feedId": "feed-bloomberg-chat-001",
  "feedName": "Bloomberg Terminal Chat",
  "feedType": "XML",
  "version": "1.0",
  
  "source": {
    "type": "SFTP",
    "connection": {
      "host": "sftp.bloomberg.com",
      "port": 22,
      "credentialsSecret": "keyvault://feeds/bloomberg-sftp-creds"
    },
    "filePattern": "chat_export_*.xml",
    "schedule": "0 */4 * * *"
  },

  "parsing": {
    "format": "XML",
    "rootElement": "//ChatExport/Conversations/Conversation",
    "namespaces": {
      "bb": "http://bloomberg.com/chat/v1"
    }
  },

  "fieldMappings": {
    "recordId": {
      "expression": "@ConversationId",
      "type": "string",
      "required": true
    },
    "timestamp": {
      "expression": "Messages/Message[1]/@Timestamp",
      "type": "datetime",
      "format": "yyyy-MM-ddTHH:mm:ssZ",
      "required": true
    },
    "sender": {
      "id": "Participants/Participant[@Role='Sender']/@UserId",
      "email": "Participants/Participant[@Role='Sender']/Email/text()",
      "name": "Participants/Participant[@Role='Sender']/DisplayName/text()"
    },
    "recipients": {
      "arrayExpression": "Participants/Participant[@Role='Recipient']",
      "itemMappings": {
        "id": "@UserId",
        "email": "Email/text()",
        "name": "DisplayName/text()"
      }
    },
    "subject": {
      "expression": "Topic/text()",
      "type": "string",
      "defaultValue": "[No Subject]"
    },
    "content": {
      "expression": "Messages/Message/Content/text()",
      "type": "string",
      "concatenate": true,
      "separator": "\n---\n"
    },
    "attachments": {
      "arrayExpression": "Messages/Message/Attachments/Attachment",
      "itemMappings": {
        "id": "@AttachmentId",
        "name": "FileName/text()",
        "size": "FileSize/text()",
        "hash": "Checksum/text()"
      }
    },
    "customFields": {
      "chatRoomId": "RoomId/text()",
      "chatType": "@Type",
      "classification": "SecurityClassification/text()"
    }
  },

  "transformations": [
    {
      "field": "sender.email",
      "transform": "lowercase"
    },
    {
      "field": "timestamp",
      "transform": "toUtc"
    }
  ],

  "validation": {
    "schemaRef": "schemas/bloomberg-chat-v1.json",
    "rules": [
      { "field": "recordId", "rule": "required" },
      { "field": "sender.email", "rule": "email" },
      { "field": "timestamp", "rule": "notFuture" }
    ]
  },

  "integrityConfig": {
    "hashFields": ["content", "attachments"],
    "algorithm": "SHA256"
  },

  "reconciliationConfig": {
    "keyFields": ["recordId", "timestamp"],
    "countTolerance": 0.001
  }
}
```

---

## REST API Feed Example (Exchange Email)

```json
{
  "feedId": "feed-exchange-email-001",
  "feedName": "Microsoft Exchange Emails",
  "feedType": "REST_API",

  "source": {
    "type": "REST",
    "baseUrl": "https://graph.microsoft.com/v1.0",
    "endpoints": [
      {
        "name": "messages",
        "path": "/users/{userId}/messages",
        "method": "GET",
        "pagination": {
          "type": "nextLink",
          "nextLinkField": "@odata.nextLink"
        }
      }
    ],
    "authentication": {
      "type": "OAuth2_ClientCredentials",
      "tokenUrl": "https://login.microsoftonline.com/{tenantId}/oauth2/v2.0/token",
      "scopes": ["https://graph.microsoft.com/.default"],
      "clientIdSecret": "keyvault://feeds/msgraph-client-id",
      "clientSecretSecret": "keyvault://feeds/msgraph-client-secret"
    }
  },

  "parsing": {
    "format": "JSON",
    "rootElement": "$.value[*]"
  },

  "fieldMappings": {
    "recordId": {
      "expression": "$.id",
      "required": true
    },
    "timestamp": {
      "expression": "$.sentDateTime",
      "type": "datetime",
      "format": "ISO8601"
    },
    "sender": {
      "id": "$.from.emailAddress.address",
      "email": "$.from.emailAddress.address",
      "name": "$.from.emailAddress.name"
    },
    "recipients": {
      "arrayExpression": "$.toRecipients[*]",
      "itemMappings": {
        "email": "$.emailAddress.address",
        "name": "$.emailAddress.name",
        "type": { "defaultValue": "TO" }
      }
    },
    "subject": "$.subject",
    "content": "$.body.content",
    "contentType": "$.body.contentType",
    "attachments": {
      "arrayExpression": "$.attachments[*]",
      "itemMappings": {
        "id": "$.id",
        "name": "$.name",
        "size": "$.size",
        "contentType": "$.contentType"
      }
    },
    "customFields": {
      "importance": "$.importance",
      "conversationId": "$.conversationId",
      "isRead": "$.isRead",
      "categories": "$.categories"
    }
  }
}
```

---

## Feed Onboarding Workflow

```mermaid
flowchart TB
    subgraph Discovery["1️⃣ Discovery Phase"]
        Sample[Obtain Sample Data]
        Analyze[Analyze Structure]
        Document[Document Fields]
    end

    subgraph Mapping["2️⃣ Mapping Phase"]
        Identify[Identify Required CDM Fields]
        Write[Write Field Expressions]
        Validate[Validate Expressions]
    end

    subgraph Config["3️⃣ Configuration Phase"]
        Create[Create Feed Config JSON]
        Upload[Upload to Config Store]
        Test[Test Connection]
    end

    subgraph Deploy["4️⃣ Activation Phase"]
        DryRun[Dry Run with Sample]
        Review[Review Parsed Output]
        Activate[Activate Feed]
    end

    Discovery --> Mapping --> Config --> Deploy
```

### Step-by-Step Process

| Step | Action | Output |
|------|--------|--------|
| **1. Get Sample** | Obtain 50-100 sample records from the feed | Raw XML/JSON files |
| **2. Analyze** | Identify all fields, nesting, arrays | Field inventory document |
| **3. Map to CDM** | Determine which source fields → which CDM fields | Mapping spreadsheet |
| **4. Write Expressions** | Create JSONPath/XPath for each mapping | Feed config JSON |
| **5. Test Parse** | Run parser against sample data | Parsed CDM records |
| **6. Verify** | Compare parsed output vs expected | Validation report |
| **7. Configure Validation** | Set up validation rules | Rule configuration |
| **8. Dry Run** | Process real data in test mode | Test batch results |
| **9. Activate** | Enable feed in production | Live feed |

---

## UI: Feed Configuration Portal

The React dashboard includes a **Feed Configuration Wizard**:

```
┌─────────────────────────────────────────────────────────────────┐
│  📋 New Feed Configuration                              Step 2/5 │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Feed Name: Bloomberg Terminal Chat                              │
│  Feed Type: ○ REST API  ● XML  ○ File                           │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────────┐│
│  │ Sample Data Preview                                         ││
│  │ <Conversation Id="C123">                                   ││
│  │   <Participants>                                           ││
│  │     <Participant Role="Sender" UserId="U001">              ││
│  │...                                                         ││
│  └─────────────────────────────────────────────────────────────┘│
│                                                                  │
│  Field Mappings:                                                 │
│  ┌──────────────┬────────────────────────────────┬────────────┐│
│  │ CDM Field    │ XPath Expression               │ Test Value ││
│  ├──────────────┼────────────────────────────────┼────────────┤│
│  │ recordId*    │ @ConversationId                │ C123     ✓ ││
│  │ sender.email │ Participants/Parti.../Email    │ j@bb.com ✓ ││
│  │ timestamp*   │ Messages/Message[1]/@Timestamp │ 2026-01... ││
│  │ + Add Field  │                                │            ││
│  └──────────────┴────────────────────────────────┴────────────┘│
│                                                                  │
│  [◀ Back]                              [Test Mapping] [Next ▶]  │
└─────────────────────────────────────────────────────────────────┘
```

**Features:**
- **Sample data upload** - Paste or upload sample XML/JSON
- **Visual field picker** - Click on sample data to auto-generate expressions
- **Live testing** - See extracted values as you configure
- **Validation** - Highlights missing required fields

---

## Handling Field Variations

### Optional Fields

```json
{
  "fieldMappings": {
    "subject": {
      "expression": "$.subject",
      "required": false,
      "defaultValue": "[No Subject]"
    }
  }
}
```

### Conditional Mappings

```json
{
  "fieldMappings": {
    "contentType": {
      "conditions": [
        { "when": "$.body.contentType == 'html'", "value": "HTML" },
        { "when": "$.body.contentType == 'text'", "value": "TEXT" },
        { "default": "UNKNOWN" }
      ]
    }
  }
}
```

### Nested/Complex Arrays

```json
{
  "fieldMappings": {
    "allParticipants": {
      "merge": [
        { "arrayExpression": "$.toRecipients[*]", "addField": { "role": "TO" } },
        { "arrayExpression": "$.ccRecipients[*]", "addField": { "role": "CC" } },
        { "arrayExpression": "$.bccRecipients[*]", "addField": { "role": "BCC" } }
      ]
    }
  }
}
```

### Computed Fields

```json
{
  "fieldMappings": {
    "participantCount": {
      "compute": "count($.toRecipients) + count($.ccRecipients) + 1"
    },
    "hasAttachments": {
      "compute": "count($.attachments) > 0"
    }
  }
}
```

---

## Summary

| Question | Answer |
|----------|--------|
| How do we know which fields to extract? | **You define them in the feed configuration** with JSONPath/XPath expressions |
| What if feeds have different structures? | **Each feed has its own config** mapping to the same Canonical Data Model |
| Do we need code changes for new feeds? | **No** - just create a new JSON configuration file |
| How do we handle optional/missing fields? | **Default values, conditional logic, and required flags** in config |
| How do we test before going live? | **Dry-run mode** parses sample data and shows results |

This approach gives you **flexibility for 120+ diverse feeds** while maintaining a **consistent internal data model** for validation.
