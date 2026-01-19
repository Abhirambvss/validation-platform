# Validation Tool - Technical Specifications

This document provides detailed technical specifications for the Validation Tool components.

---

## Table of Contents

1. [Canonical Data Model](#canonical-data-model)
2. [Validation Rule Specifications](#validation-rule-specifications)
3. [Database Schema](#database-schema)
4. [Message Queue Contracts](#message-queue-contracts)
5. [Error Handling & Retry Policies](#error-handling--retry-policies)
6. [Monitoring & Observability](#monitoring--observability)

---

## Canonical Data Model

All feeds normalize to this common structure for feed-agnostic processing.

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "CanonicalRecord",
  "type": "object",
  "properties": {
    "recordId": {
      "type": "string",
      "description": "Unique identifier for the record"
    },
    "feedId": {
      "type": "string",
      "format": "uuid"
    },
    "batchId": {
      "type": "string",
      "format": "uuid"
    },
    "sourceSystem": {
      "type": "string",
      "description": "Origin system identifier"
    },
    "recordType": {
      "type": "string",
      "enum": ["EMAIL", "CHAT", "VOICE", "SMS", "SOCIAL", "OTHER"]
    },
    "timestamp": {
      "type": "string",
      "format": "date-time",
      "description": "Original message timestamp"
    },
    "ingestedAt": {
      "type": "string",
      "format": "date-time"
    },
    "metadata": {
      "type": "object",
      "properties": {
        "sender": {
          "type": "object",
          "properties": {
            "id": { "type": "string" },
            "email": { "type": "string", "format": "email" },
            "name": { "type": "string" },
            "department": { "type": "string" }
          }
        },
        "recipients": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "id": { "type": "string" },
              "email": { "type": "string" },
              "name": { "type": "string" },
              "type": { "type": "string", "enum": ["TO", "CC", "BCC"] }
            }
          }
        },
        "subject": { "type": "string" },
        "conversationId": { "type": "string" },
        "threadId": { "type": "string" },
        "importance": { "type": "string" },
        "classification": { "type": "string" },
        "customFields": {
          "type": "object",
          "additionalProperties": true
        }
      }
    },
    "content": {
      "type": "object",
      "properties": {
        "body": { "type": "string" },
        "bodyFormat": { "type": "string", "enum": ["TEXT", "HTML", "MARKDOWN"] },
        "attachments": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "id": { "type": "string" },
              "name": { "type": "string" },
              "size": { "type": "integer" },
              "contentType": { "type": "string" },
              "hash": { "type": "string" }
            }
          }
        }
      }
    },
    "integrity": {
      "type": "object",
      "properties": {
        "contentHash": { "type": "string" },
        "hashAlgorithm": { "type": "string", "enum": ["SHA256", "SHA512", "MD5"] },
        "checksum": { "type": "string" },
        "digitalSignature": { "type": "string" },
        "signatureVerified": { "type": "boolean" }
      }
    },
    "rawData": {
      "type": "string",
      "description": "Base64 encoded original raw data"
    }
  },
  "required": ["recordId", "feedId", "recordType", "timestamp", "metadata"]
}
```

---

## Validation Rule Specifications

### Rule Types

| Rule Type | Description | Configuration |
|-----------|-------------|---------------|
| `REQUIRED` | Field must exist and not be empty | `{ "field": "path.to.field" }` |
| `FORMAT` | Value must match format | `{ "field": "...", "format": "email|date|uuid|regex" }` |
| `RANGE` | Numeric value within range | `{ "field": "...", "min": 0, "max": 100 }` |
| `LENGTH` | String length constraints | `{ "field": "...", "minLength": 1, "maxLength": 500 }` |
| `ENUM` | Value in allowed set | `{ "field": "...", "values": ["A", "B", "C"] }` |
| `MATCH` | Source-target field match | `{ "sourceField": "...", "targetField": "..." }` |
| `HASH_COMPARE` | Content hash validation | `{ "contentField": "...", "algorithm": "SHA256" }` |
| `CUSTOM` | Custom rule implementation | `{ "ruleClass": "CustomRuleClassName", "params": {} }` |

### Severity Levels

```csharp
public enum ValidationSeverity
{
    Critical = 1,   // Blocks batch, triggers immediate alert
    Error = 2,      // Marks record as failed, continues batch
    Warning = 3,    // Logs issue, record still passes
    Info = 4        // Informational only
}
```

### Rule Configuration Schema

```json
{
  "ruleId": "rule-email-sender-required",
  "ruleName": "Sender Email Required",
  "ruleType": "REQUIRED",
  "feedId": "*",
  "recordTypes": ["EMAIL"],
  "isActive": true,
  "severity": "Critical",
  "configuration": {
    "field": "metadata.sender.email"
  },
  "errorMessage": "Sender email is required for all email records",
  "remediation": "Check source system for missing sender data"
}
```

---

## Database Schema

### PostgreSQL DDL

```sql
-- Extensions
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS "pgcrypto";

-- Enums
CREATE TYPE feed_type AS ENUM ('XML', 'REST_API', 'FILE', 'SFTP');
CREATE TYPE batch_status AS ENUM ('CREATED', 'IN_PROGRESS', 'VALIDATED', 'COMPLETED', 'PARTIAL_FAILURE', 'FAILED');
CREATE TYPE validation_status AS ENUM ('PENDING', 'PASSED', 'FAILED', 'SKIPPED');
CREATE TYPE validation_severity AS ENUM ('CRITICAL', 'ERROR', 'WARNING', 'INFO');
CREATE TYPE record_type AS ENUM ('EMAIL', 'CHAT', 'VOICE', 'SMS', 'SOCIAL', 'OTHER');

-- Feeds Table
CREATE TABLE feeds (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    name VARCHAR(255) NOT NULL UNIQUE,
    feed_type feed_type NOT NULL,
    description TEXT,
    configuration JSONB NOT NULL,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    created_by VARCHAR(255),
    updated_by VARCHAR(255)
);

CREATE INDEX idx_feeds_active ON feeds(is_active);
CREATE INDEX idx_feeds_type ON feeds(feed_type);

-- Batches Table
CREATE TABLE batches (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    feed_id UUID NOT NULL REFERENCES feeds(id),
    batch_number VARCHAR(100) NOT NULL,
    parent_batch_id UUID REFERENCES batches(id),
    status batch_status DEFAULT 'CREATED',
    scheduled_at TIMESTAMP WITH TIME ZONE,
    started_at TIMESTAMP WITH TIME ZONE,
    completed_at TIMESTAMP WITH TIME ZONE,
    data_start_time TIMESTAMP WITH TIME ZONE,
    data_end_time TIMESTAMP WITH TIME ZONE,
    total_records INTEGER DEFAULT 0,
    validated_records INTEGER DEFAULT 0,
    failed_records INTEGER DEFAULT 0,
    skipped_records INTEGER DEFAULT 0,
    checkpoint JSONB,
    metadata JSONB,
    is_rerun BOOLEAN DEFAULT false,
    rerun_reason TEXT,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    created_by VARCHAR(255),
    
    CONSTRAINT unique_batch_per_feed UNIQUE (feed_id, batch_number)
);

CREATE INDEX idx_batches_feed ON batches(feed_id);
CREATE INDEX idx_batches_status ON batches(status);
CREATE INDEX idx_batches_created ON batches(created_at DESC);
CREATE INDEX idx_batches_data_range ON batches(data_start_time, data_end_time);

-- Validation Rules Table
CREATE TABLE validation_rules (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    feed_id UUID REFERENCES feeds(id),
    rule_name VARCHAR(255) NOT NULL,
    rule_type VARCHAR(50) NOT NULL,
    record_types record_type[] DEFAULT '{}',
    severity validation_severity NOT NULL,
    configuration JSONB NOT NULL,
    error_message TEXT,
    remediation TEXT,
    is_active BOOLEAN DEFAULT true,
    execution_order INTEGER DEFAULT 100,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_rules_feed ON validation_rules(feed_id);
CREATE INDEX idx_rules_active ON validation_rules(is_active);

-- Source Records Table (Partitioned by date)
CREATE TABLE source_records (
    id UUID DEFAULT uuid_generate_v4(),
    batch_id UUID NOT NULL,
    record_id VARCHAR(500) NOT NULL,
    feed_id UUID NOT NULL,
    record_type record_type NOT NULL,
    source_timestamp TIMESTAMP WITH TIME ZONE NOT NULL,
    ingested_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    metadata JSONB NOT NULL,
    content_hash VARCHAR(128),
    raw_data_ref VARCHAR(500),
    partition_date DATE NOT NULL,
    
    PRIMARY KEY (id, partition_date)
) PARTITION BY RANGE (partition_date);

-- Create partitions (example for one year)
CREATE TABLE source_records_2026_q1 PARTITION OF source_records
    FOR VALUES FROM ('2026-01-01') TO ('2026-04-01');
CREATE TABLE source_records_2026_q2 PARTITION OF source_records
    FOR VALUES FROM ('2026-04-01') TO ('2026-07-01');

CREATE INDEX idx_source_records_batch ON source_records(batch_id);
CREATE INDEX idx_source_records_record_id ON source_records(record_id);
CREATE INDEX idx_source_records_timestamp ON source_records(source_timestamp);

-- Validation Results Table (Partitioned)
CREATE TABLE validation_results (
    id UUID DEFAULT uuid_generate_v4(),
    batch_id UUID NOT NULL,
    source_record_id UUID NOT NULL,
    target_record_id VARCHAR(500),
    rule_id UUID REFERENCES validation_rules(id),
    validation_type VARCHAR(50) NOT NULL,
    status validation_status NOT NULL,
    severity validation_severity,
    discrepancies JSONB,
    source_value TEXT,
    target_value TEXT,
    validated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    partition_date DATE NOT NULL,
    
    PRIMARY KEY (id, partition_date)
) PARTITION BY RANGE (partition_date);

CREATE INDEX idx_validation_results_batch ON validation_results(batch_id);
CREATE INDEX idx_validation_results_status ON validation_results(status);

-- Reconciliation Results Table
CREATE TABLE reconciliation_results (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    batch_id UUID NOT NULL REFERENCES batches(id),
    source_count INTEGER NOT NULL,
    target_count INTEGER NOT NULL,
    matched_count INTEGER NOT NULL,
    missing_count INTEGER NOT NULL,
    duplicate_count INTEGER NOT NULL,
    orphan_count INTEGER NOT NULL,
    variance_percentage DECIMAL(5,2),
    reconciliation_keys JSONB,
    missing_records JSONB,
    duplicate_records JSONB,
    orphan_records JSONB,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_reconciliation_batch ON reconciliation_results(batch_id);

-- Audit Log Table (Immutable)
CREATE TABLE audit_logs (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    entity_type VARCHAR(50) NOT NULL,
    entity_id UUID NOT NULL,
    action VARCHAR(100) NOT NULL,
    performed_by VARCHAR(255) NOT NULL,
    performed_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    ip_address INET,
    user_agent TEXT,
    before_state JSONB,
    after_state JSONB,
    metadata JSONB
);

CREATE INDEX idx_audit_entity ON audit_logs(entity_type, entity_id);
CREATE INDEX idx_audit_performed ON audit_logs(performed_at DESC);
CREATE INDEX idx_audit_user ON audit_logs(performed_by);

-- Alert Configuration Table
CREATE TABLE alert_configurations (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    feed_id UUID REFERENCES feeds(id),
    alert_type VARCHAR(50) NOT NULL,
    trigger_condition JSONB NOT NULL,
    notification_channels JSONB NOT NULL,
    is_active BOOLEAN DEFAULT true,
    cooldown_minutes INTEGER DEFAULT 60,
    last_triggered_at TIMESTAMP WITH TIME ZONE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- Views
CREATE VIEW v_batch_summary AS
SELECT 
    b.id,
    b.batch_number,
    f.name as feed_name,
    b.status,
    b.total_records,
    b.validated_records,
    b.failed_records,
    CASE 
        WHEN b.total_records > 0 
        THEN ROUND((b.validated_records::DECIMAL / b.total_records) * 100, 2)
        ELSE 0 
    END as success_rate,
    b.started_at,
    b.completed_at,
    EXTRACT(EPOCH FROM (b.completed_at - b.started_at)) as duration_seconds
FROM batches b
JOIN feeds f ON b.feed_id = f.id;

CREATE VIEW v_daily_validation_stats AS
SELECT 
    DATE(b.created_at) as date,
    f.name as feed_name,
    COUNT(*) as batch_count,
    SUM(b.total_records) as total_records,
    SUM(b.validated_records) as validated_records,
    SUM(b.failed_records) as failed_records,
    ROUND(AVG(CASE 
        WHEN b.total_records > 0 
        THEN (b.validated_records::DECIMAL / b.total_records) * 100
        ELSE 0 
    END), 2) as avg_success_rate
FROM batches b
JOIN feeds f ON b.feed_id = f.id
GROUP BY DATE(b.created_at), f.name;
```

---

## Message Queue Contracts

### Azure Service Bus Topics & Subscriptions

| Topic | Description | Subscriptions |
|-------|-------------|---------------|
| `batch-events` | Batch lifecycle events | `batch-processor`, `metrics-collector`, `alerting` |
| `validation-requests` | Records to validate | `metadata-validator`, `integrity-validator` |
| `validation-results` | Validation outcomes | `result-aggregator`, `alerting` |
| `reconciliation-requests` | Reconciliation jobs | `reconciliation-engine` |
| `alerts` | Alert notifications | `email-sender`, `teams-sender`, `pagerduty` |

### Message Schemas

#### BatchCreatedEvent

```json
{
  "eventType": "BatchCreated",
  "eventId": "uuid",
  "timestamp": "2026-01-18T17:44:15Z",
  "correlationId": "uuid",
  "payload": {
    "batchId": "uuid",
    "feedId": "uuid",
    "feedName": "Exchange Email Feed",
    "batchNumber": "BATCH-2026-01-18-001",
    "dataStartTime": "2026-01-18T00:00:00Z",
    "dataEndTime": "2026-01-18T12:00:00Z",
    "triggeredBy": "scheduler|manual|rerun",
    "parentBatchId": "uuid|null"
  }
}
```

#### ValidationRequestMessage

```json
{
  "messageType": "ValidationRequest",
  "messageId": "uuid",
  "correlationId": "uuid",
  "timestamp": "2026-01-18T17:44:15Z",
  "payload": {
    "batchId": "uuid",
    "recordId": "uuid",
    "validationType": "METADATA|INTEGRITY|RECONCILIATION",
    "sourceRecord": { },
    "targetRecord": { },
    "rules": [ ]
  }
}
```

#### ValidationResultMessage

```json
{
  "messageType": "ValidationResult",
  "messageId": "uuid",
  "correlationId": "uuid",
  "timestamp": "2026-01-18T17:44:15Z",
  "payload": {
    "batchId": "uuid",
    "recordId": "uuid",
    "validationType": "METADATA",
    "status": "PASSED|FAILED",
    "results": [
      {
        "ruleId": "uuid",
        "ruleName": "Sender Email Required",
        "status": "PASSED|FAILED",
        "severity": "CRITICAL",
        "discrepancy": {
          "field": "metadata.sender.email",
          "expected": "john@company.com",
          "actual": null,
          "message": "Field is missing"
        }
      }
    ]
  }
}
```

---

## Error Handling & Retry Policies

### Retry Configuration

```csharp
public class RetryPolicyConfiguration
{
    // Exponential backoff for transient failures
    public ExponentialBackoffPolicy TransientPolicy { get; } = new()
    {
        MaxRetries = 5,
        InitialDelayMs = 1000,
        MaxDelayMs = 30000,
        BackoffMultiplier = 2.0,
        JitterPercent = 20
    };

    // Immediate retry for network blips
    public ImmediateRetryPolicy NetworkPolicy { get; } = new()
    {
        MaxRetries = 3,
        DelayBetweenRetriesMs = 100
    };

    // Dead letter after retries exhausted
    public DeadLetterPolicy DeadLetterPolicy { get; } = new()
    {
        EnableDeadLettering = true,
        MaxDeliveryCount = 10,
        DeadLetterReason = "MaxRetriesExceeded"
    };
}
```

### Circuit Breaker Pattern

```csharp
public class CircuitBreakerConfiguration
{
    public int FailureThreshold { get; set; } = 5;
    public TimeSpan OpenDuration { get; set; } = TimeSpan.FromMinutes(1);
    public int SuccessThresholdToClose { get; set; } = 3;
}
```

### Error Categories

| Category | Retry Strategy | Example |
|----------|----------------|---------|
| Transient | Exponential backoff | Network timeout, 503 errors |
| Throttling | Backoff with longer delays | Rate limiting, 429 errors |
| Data | No retry, log and continue | Invalid record format |
| Critical | No retry, pause batch, alert | Database connection lost |
| External | Limited retries | ThetaLake API unavailable |

---

## Monitoring & Observability

### Metrics (Prometheus/Azure Monitor)

```
# Counter metrics
validation_records_processed_total{feed, batch, status} 
validation_rules_executed_total{rule_type, severity, result}
batches_completed_total{feed, status}
api_requests_total{endpoint, method, status_code}

# Gauge metrics
batch_processing_current{feed}
queue_depth{topic}
active_connections{service}

# Histogram metrics
validation_duration_seconds{feed, validation_type}
record_processing_duration_seconds{feed}
batch_completion_duration_seconds{feed}
api_request_duration_seconds{endpoint}
```

### Structured Logging

```csharp
public static class LogEventNames
{
    public const string BatchStarted = "BatchStarted";
    public const string BatchCompleted = "BatchCompleted";
    public const string ValidationFailed = "ValidationFailed";
    public const string RecordProcessed = "RecordProcessed";
    public const string ExternalApiCall = "ExternalApiCall";
    public const string ErrorOccurred = "ErrorOccurred";
}

// Usage
_logger.LogInformation(
    LogEventNames.BatchStarted,
    "Batch {BatchId} started for feed {FeedName} with {RecordCount} records",
    batchId, feedName, recordCount);
```

### Health Checks

```csharp
public class HealthCheckConfiguration
{
    public List<HealthCheck> Checks { get; } = new()
    {
        new HealthCheck("PostgreSQL", CheckType.Database, "/health/db"),
        new HealthCheck("Redis", CheckType.Cache, "/health/cache"),
        new HealthCheck("ServiceBus", CheckType.MessageQueue, "/health/servicebus"),
        new HealthCheck("ThetaLake", CheckType.ExternalApi, "/health/thetalake"),
        new HealthCheck("BlobStorage", CheckType.Storage, "/health/storage")
    };
}
```

### Distributed Tracing

```
TraceId: parent-trace-id
    └── SpanId: batch-orchestrator
        ├── SpanId: ingestion-service
        │   └── SpanId: thetalake-fetch
        ├── SpanId: metadata-validation
        │   ├── SpanId: rule-execution-1
        │   └── SpanId: rule-execution-2
        ├── SpanId: integrity-validation
        └── SpanId: result-aggregation
```

---

## Security Specifications

### Authentication Flow

```mermaid
sequenceDiagram
    participant User
    participant React App
    participant Azure AD
    participant API Gateway
    participant Services

    User->>React App: Access Application
    React App->>Azure AD: Redirect to Login
    Azure AD->>User: Authenticate (SSO/MFA)
    User->>Azure AD: Credentials
    Azure AD->>React App: ID Token + Access Token
    React App->>API Gateway: Request + Bearer Token
    API Gateway->>Azure AD: Validate Token
    Azure AD->>API Gateway: Token Valid + Claims
    API Gateway->>Services: Authorized Request
    Services->>API Gateway: Response
    API Gateway->>React App: Response
```

### RBAC Roles

| Role | Permissions |
|------|-------------|
| `Admin` | Full access, user management, system config |
| `Operator` | Manage feeds, trigger batches, view all results |
| `Auditor` | View-only, export reports, access audit logs |
| `Viewer` | View dashboards and validation results |
| `Service` | API access for automated systems |

### Data Encryption

| Data State | Encryption |
|------------|------------|
| At Rest (PostgreSQL) | TDE with Azure-managed keys |
| At Rest (Blob) | AES-256 with customer-managed keys |
| In Transit | TLS 1.3 |
| Secrets | Azure Key Vault with RBAC |
| Sensitive Fields | Column-level encryption |

---

## Deployment Specifications

### Kubernetes Resources per Service

```yaml
# Example: Validation Service
apiVersion: apps/v1
kind: Deployment
metadata:
  name: validation-service
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    spec:
      containers:
      - name: validation-service
        resources:
          requests:
            cpu: "500m"
            memory: "512Mi"
          limits:
            cpu: "2000m"
            memory: "2Gi"
        livenessProbe:
          httpGet:
            path: /health/live
            port: 8080
          initialDelaySeconds: 10
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /health/ready
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 5
```

### Horizontal Pod Autoscaler

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: validation-service-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: validation-service
  minReplicas: 3
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: External
    external:
      metric:
        name: servicebus_queue_length
        selector:
          matchLabels:
            queue: validation-requests
      target:
        type: AverageValue
        averageValue: 1000
```

---

This document should be read in conjunction with the main [implementation_plan.md](file:///C:/Users/abhir/.gemini/antigravity/brain/9796089c-9a80-48d9-8b2f-05f7d5543c18/implementation_plan.md).
