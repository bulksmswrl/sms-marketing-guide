# Bulk SMS API Examples

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Node.js](https://img.shields.io/badge/Node.js-18%2B-brightgreen.svg)
![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)
![API Style](https://img.shields.io/badge/API-REST-orange.svg)
![GitHub stars](https://img.shields.io/github/stars/your-org/bulk-sms-api-examples?style=social)

A provider-neutral collection of patterns, examples, and operational guidance for integrating a **bulk SMS API** into production applications.

This repository is designed for developers, platform engineers, technical marketers, and product teams building systems for:

* Transactional notifications
* Account and security alerts
* Consent-based promotional campaigns
* Delivery status processing
* Contact segmentation
* Scheduled messaging
* Provider failover
* Messaging analytics

The examples use a fictional REST API so that the architectural patterns can be adapted to most SMS gateway platforms. Provider-specific authentication, sender registration, throughput limits, and compliance requirements will vary.

> [!IMPORTANT]
> This project is an educational toolkit, not legal advice. Always verify the messaging, privacy, consumer-protection, sender-registration, and data-retention rules applicable to every country in which recipients are located.

## Table of Contents

* [Why This Repository Exists](#why-this-repository-exists)
* [Messaging Architecture](#messaging-architecture)
* [Repository Structure](#repository-structure)
* [Requirements](#requirements)
* [Installation](#installation)
* [Configuration](#configuration)
* [Quick Start](#quick-start)
* [API Model](#api-model)
* [cURL Examples](#curl-examples)
* [JavaScript Examples](#javascript-examples)
* [Python Examples](#python-examples)
* [Bulk Dispatch](#bulk-dispatch)
* [Delivery Status Webhooks](#delivery-status-webhooks)
* [Retries and Idempotency](#retries-and-idempotency)
* [Message Classification](#message-classification)
* [Consent and Suppression](#consent-and-suppression)
* [Deliverability](#deliverability)
* [Observability](#observability)
* [Security](#security)
* [Testing](#testing)
* [Production Checklist](#production-checklist)
* [Best Practices](#best-practices)
* [Provider Evaluation](#provider-evaluation)
* [Roadmap](#roadmap)
* [Changelog](#changelog)
* [Contributing](#contributing)
* [FAQ](#faq)
* [Resources](#resources)
* [Acknowledgements](#acknowledgements)
* [MIT License](#mit-license)

## Why This Repository Exists

Sending a single SMS from a command line is simple. Running a reliable messaging system is not.

A production integration must handle invalid numbers, sender restrictions, throughput limits, duplicate requests, consent records, opt-outs, delivery receipts, provider outages, country-specific routing, Unicode segmentation, and incomplete carrier feedback.

This repository focuses on those operational concerns rather than presenting an SMS API as a single HTTP request.

A typical implementation has four layers:

1. **Application layer** — decides why and when a message should be sent.
2. **Messaging service** — validates requests, applies policy, and creates jobs.
3. **Queue and workers** — control throughput and isolate provider failures.
4. **SMS provider or gateway** — routes messages toward mobile networks.

Keeping these layers separate makes it easier to change providers, introduce failover, audit messaging decisions, and protect customer-facing applications from delivery latency.

## Messaging Architecture

```mermaid
flowchart LR
    A[Application] --> B[Messaging API]
    B --> C{Policy Engine}
    C -->|Allowed| D[Message Queue]
    C -->|Blocked| E[Suppression Log]
    D --> F[Dispatch Workers]
    F --> G[Primary SMS Gateway]
    F -. failover .-> H[Secondary Gateway]
    G --> I[Mobile Networks]
    H --> I
    I --> J[Recipient]
    G --> K[Status Webhook]
    H --> K
    K --> L[Delivery Processor]
    L --> M[(Message Database)]
    L --> N[Metrics and Alerts]
```

The policy engine should evaluate more than message syntax. Depending on the use case, it may check:

* Recipient consent
* Suppression status
* Message category
* Local quiet hours
* Sender eligibility
* Country restrictions
* Campaign limits
* URL policy
* Duplicate-message risk

The API should acknowledge accepted work quickly and perform carrier-facing delivery asynchronously.

## Repository Structure

```text
bulk-sms-api-examples/
├── examples/
│   ├── curl/
│   │   ├── send-message.sh
│   │   ├── send-batch.sh
│   │   └── get-status.sh
│   ├── javascript/
│   │   ├── send-message.js
│   │   ├── send-batch.js
│   │   ├── webhook-server.js
│   │   └── retry-worker.js
│   └── python/
│       ├── send_message.py
│       ├── send_batch.py
│       ├── webhook_server.py
│       └── retry_worker.py
├── fixtures/
│   ├── contacts.example.json
│   ├── delivery-receipt.json
│   └── messages.example.json
├── src/
│   ├── validation/
│   ├── normalization/
│   ├── policy/
│   └── observability/
├── tests/
│   ├── unit/
│   └── integration/
├── .env.example
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
├── package.json
├── pyproject.toml
└── README.md
```

The language examples are intentionally independent. You can copy one implementation without installing both runtime environments.

## Requirements

For JavaScript examples:

* Node.js 18 or later
* npm 9 or later

For Python examples:

* Python 3.10 or later
* pip or another PEP-compatible package manager

For all examples:

* An HTTPS-capable SMS gateway account
* An API token stored outside source control
* A registered or approved sender where required
* A public HTTPS endpoint for delivery webhooks
* Test recipients with documented permission

## Installation

Clone the repository:

```bash
git clone https://github.com/your-org/bulk-sms-api-examples.git
cd bulk-sms-api-examples
```

Install JavaScript dependencies:

```bash
npm install
```

Install Python dependencies:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

On Windows PowerShell, activate the environment with:

```powershell
.venv\Scripts\Activate.ps1
```

Create a local configuration file:

```bash
cp .env.example .env
```

Never commit `.env`, API credentials, production phone numbers, or webhook secrets.

## Configuration

Example `.env`:

```dotenv
SMS_API_BASE_URL=https://api.example-sms.test/v1
SMS_API_TOKEN=replace-with-a-secret-token
SMS_SENDER_ID=ExampleApp
SMS_WEBHOOK_SECRET=replace-with-a-webhook-secret
SMS_REQUEST_TIMEOUT_MS=10000
SMS_MAX_RETRIES=4
```

Recommended configuration rules:

| Variable                 | Purpose               | Production guidance                |
| ------------------------ | --------------------- | ---------------------------------- |
| `SMS_API_BASE_URL`       | Provider API root     | Pin to the documented API version  |
| `SMS_API_TOKEN`          | API authentication    | Load from a secret manager         |
| `SMS_SENDER_ID`          | Default sender        | Validate per destination country   |
| `SMS_WEBHOOK_SECRET`     | Callback verification | Rotate independently from API keys |
| `SMS_REQUEST_TIMEOUT_MS` | HTTP timeout          | Use bounded timeouts               |
| `SMS_MAX_RETRIES`        | Retry limit           | Retry only eligible failures       |

Avoid using one unrestricted credential for development, staging, and production. Where supported, create scoped credentials with the minimum required permissions.

## Quick Start

The fictional API accepts this JSON request:

```json
{
  "to": "+12025550123",
  "from": "ExampleApp",
  "type": "transactional",
  "text": "Your order 4821 has shipped.",
  "client_reference": "order-4821-shipped",
  "status_callback": "https://app.example.com/webhooks/sms"
}
```

A successful asynchronous response might look like:

```json
{
  "id": "msg_01J7YJ7B6DF2M5K9J8YKG4P6MX",
  "status": "accepted",
  "to": "+12025550123",
  "segments": 1,
  "created_at": "2026-07-27T09:30:00Z"
}
```

“Accepted” means that the gateway has accepted the request for processing. It does not prove that the recipient’s handset received the message.

## API Model

A provider-neutral message resource can be modeled with the following fields:

| Field              |      Type |    Required | Description                              |
| ------------------ | --------: | ----------: | ---------------------------------------- |
| `to`               |    string |         Yes | Recipient in E.164 format                |
| `from`             |    string |     Usually | Approved sender identity                 |
| `text`             |    string |         Yes | Message content                          |
| `type`             |      enum |         Yes | `transactional`, `otp`, or `promotional` |
| `client_reference` |    string | Recommended | Internal traceable identifier            |
| `status_callback`  |       URI | Recommended | Delivery-status endpoint                 |
| `send_at`          | timestamp |          No | Scheduled dispatch time                  |
| `metadata`         |    object |          No | Non-sensitive application context        |

Do not place passwords, payment-card data, session tokens, or unnecessary personal data in `metadata`. Provider dashboards and delivery logs may expose metadata to operational users.

Use a canonical phone-number format at system boundaries. E.164-style storage reduces ambiguity, although local validation still requires country-specific numbering knowledge.

## cURL Examples

### Send One Transactional Message

```bash
curl --request POST \
  --url "${SMS_API_BASE_URL}/messages" \
  --header "Authorization: Bearer ${SMS_API_TOKEN}" \
  --header "Content-Type: application/json" \
  --header "Idempotency-Key: order-4821-shipped-v1" \
  --data '{
    "to": "+12025550123",
    "from": "ExampleApp",
    "type": "transactional",
    "text": "Your order 4821 has shipped.",
    "client_reference": "order-4821-shipped",
    "status_callback": "https://app.example.com/webhooks/sms"
  }'
```

### Send a Scheduled Message

```bash
curl --request POST \
  --url "${SMS_API_BASE_URL}/messages" \
  --header "Authorization: Bearer ${SMS_API_TOKEN}" \
  --header "Content-Type: application/json" \
  --data '{
    "to": "+12025550123",
    "from": "ExampleApp",
    "type": "transactional",
    "text": "Reminder: your appointment is tomorrow at 10:30.",
    "send_at": "2026-07-28T08:00:00Z",
    "client_reference": "appointment-993-reminder"
  }'
```

Store scheduling timestamps in UTC. Apply the recipient’s time zone before creating the request, particularly when quiet-hour restrictions apply.

### Retrieve Message Status

```bash
curl --request GET \
  --url "${SMS_API_BASE_URL}/messages/msg_01J7YJ7B6DF2M5K9J8YKG4P6MX" \
  --header "Authorization: Bearer ${SMS_API_TOKEN}"
```

Example status response:

```json
{
  "id": "msg_01J7YJ7B6DF2M5K9J8YKG4P6MX",
  "status": "delivered",
  "submitted_at": "2026-07-27T09:30:01Z",
  "delivered_at": "2026-07-27T09:30:05Z",
  "provider_code": "DELIVRD",
  "segments": 1
}
```

## JavaScript Examples

Node.js 18 includes a global `fetch` implementation.

```javascript
const {
  SMS_API_BASE_URL,
  SMS_API_TOKEN,
  SMS_SENDER_ID
} = process.env;

if (!SMS_API_BASE_URL || !SMS_API_TOKEN || !SMS_SENDER_ID) {
  throw new Error("Missing required SMS configuration");
}

export async function sendSms({
  to,
  text,
  type = "transactional",
  clientReference
}) {
  const controller = new AbortController();
  const timeout = setTimeout(() => controller.abort(), 10_000);

  try {
    const response = await fetch(`${SMS_API_BASE_URL}/messages`, {
      method: "POST",
      headers: {
        "Authorization": `Bearer ${SMS_API_TOKEN}`,
        "Content-Type": "application/json",
        "Idempotency-Key": clientReference
      },
      body: JSON.stringify({
        to,
        from: SMS_SENDER_ID,
        text,
        type,
        client_reference: clientReference
      }),
      signal: controller.signal
    });

    const payload = await response.json();

    if (!response.ok) {
      const error = new Error(`SMS API returned ${response.status}`);
      error.status = response.status;
      error.payload = payload;
      throw error;
    }

    return payload;
  } finally {
    clearTimeout(timeout);
  }
}

const result = await sendSms({
  to: "+12025550123",
  text: "Your verification code is 482913. It expires in 5 minutes.",
  type: "otp",
  clientReference: "login-challenge-f17b8d"
});

console.log(result.id, result.status);
```

Do not log the full OTP message in production. Log the message ID, request correlation ID, category, and redacted destination instead.

## Python Examples

The Python example uses `httpx`:

```python
import os
from dataclasses import dataclass

import httpx


@dataclass(frozen=True)
class SmsConfig:
    base_url: str
    token: str
    sender_id: str
    timeout_seconds: float = 10.0


def load_config() -> SmsConfig:
    try:
        return SmsConfig(
            base_url=os.environ["SMS_API_BASE_URL"].rstrip("/"),
            token=os.environ["SMS_API_TOKEN"],
            sender_id=os.environ["SMS_SENDER_ID"],
        )
    except KeyError as exc:
        raise RuntimeError(f"Missing environment variable: {exc.args[0]}") from exc


def send_sms(
    *,
    to: str,
    text: str,
    message_type: str,
    client_reference: str,
) -> dict:
    config = load_config()

    payload = {
        "to": to,
        "from": config.sender_id,
        "text": text,
        "type": message_type,
        "client_reference": client_reference,
    }

    headers = {
        "Authorization": f"Bearer {config.token}",
        "Idempotency-Key": client_reference,
    }

    with httpx.Client(timeout=config.timeout_seconds) as client:
        response = client.post(
            f"{config.base_url}/messages",
            json=payload,
            headers=headers,
        )
        response.raise_for_status()
        return response.json()


if __name__ == "__main__":
    result = send_sms(
        to="+12025550123",
        text="Your order 4821 has shipped.",
        message_type="transactional",
        client_reference="order-4821-shipped-v1",
    )
    print(result["id"], result["status"])
```

For high-volume workloads, use an asynchronous HTTP client, bounded concurrency, and a queue rather than creating one process per recipient.

## Bulk Dispatch

A bulk sms operation should usually create individual message records under a shared batch identifier. This preserves recipient-level status, retry, suppression, and audit history.

Example batch request:

```json
{
  "batch_reference": "service-update-2026-07-27",
  "type": "transactional",
  "from": "ExampleApp",
  "messages": [
    {
      "to": "+12025550123",
      "text": "Service maintenance starts at 22:00 UTC."
    },
    {
      "to": "+442079460123",
      "text": "Service maintenance starts at 22:00 UTC."
    }
  ],
  "status_callback": "https://app.example.com/webhooks/sms"
}
```

Avoid submitting unbounded arrays. Large payloads are harder to retry safely and may exceed proxy or provider limits.

A practical dispatch process is:

```mermaid
sequenceDiagram
    participant App
    participant API as Messaging Service
    participant DB as Message Store
    participant Q as Queue
    participant W as Worker
    participant GW as SMS Gateway

    App->>API: Create batch
    API->>DB: Save batch and recipients
    API->>Q: Enqueue message jobs
    API-->>App: 202 Accepted + batch ID
    Q->>W: Lease message job
    W->>GW: Submit message
    GW-->>W: Provider message ID
    W->>DB: Save accepted status
    GW-->>API: Delivery webhook
    API->>DB: Update final status
```

Use queue partitioning carefully. Partitioning by campaign can prevent one large campaign from blocking security or transactional sms traffic. Separate queues or reserved capacity are often appropriate for OTP and critical alerts.

### Batch Worker Example

```javascript
import pLimit from "p-limit";
import { sendSms } from "./send-message.js";

const limit = pLimit(20);

export async function dispatchBatch(messages) {
  const jobs = messages.map((message) =>
    limit(async () => {
      try {
        return await sendSms(message);
      } catch (error) {
        return {
          client_reference: message.clientReference,
          status: "failed",
          error: error.message
        };
      }
    })
  );

  return Promise.all(jobs);
}
```

Concurrency is not the same as throughput. A gateway may accept 100 concurrent requests but permit only a smaller number of message segments per second. Implement rate control using the provider’s documented limits.

## Delivery Status Webhooks

Polling every message is inefficient. Most gateways expose delivery receipts through HTTP callbacks.

Example webhook payload:

```json
{
  "event_id": "evt_01J7YK1D8Q7JQKJS4P3HMCN7CF",
  "event_type": "message.delivered",
  "created_at": "2026-07-27T09:30:05Z",
  "data": {
    "message_id": "msg_01J7YJ7B6DF2M5K9J8YKG4P6MX",
    "client_reference": "order-4821-shipped-v1",
    "status": "delivered",
    "provider_code": "DELIVRD"
  }
}
```

A webhook endpoint should:

* Require HTTPS
* Verify the provider signature
* Read the raw request body before JSON transformation when signature rules require it
* Reject stale timestamps
* Deduplicate event IDs
* Return a successful response quickly
* Process business logic asynchronously
* Preserve an audit record
* Avoid trusting callback IP allowlists as the only security control

Express example:

```javascript
import crypto from "node:crypto";
import express from "express";

const app = express();

app.post(
  "/webhooks/sms",
  express.raw({ type: "application/json" }),
  async (req, res) => {
    const signature = req.header("x-sms-signature") ?? "";
    const expected = crypto
      .createHmac("sha256", process.env.SMS_WEBHOOK_SECRET)
      .update(req.body)
      .digest("hex");

    const valid =
      signature.length === expected.length &&
      crypto.timingSafeEqual(
        Buffer.from(signature),
        Buffer.from(expected)
      );

    if (!valid) {
      return res.status(401).send("invalid signature");
    }

    const event = JSON.parse(req.body.toString("utf8"));

    // Enqueue the event instead of performing slow work here.
    await enqueueDeliveryEvent(event);

    return res.status(204).end();
  }
);

app.listen(3000);
```

Use the exact signature algorithm documented by the provider. The example above is illustrative.

## Retries and Idempotency

Retrying without an idempotency strategy can send duplicate messages.

A safe design gives each logical message a stable identifier. Repeated attempts use the same idempotency key until the application intentionally creates a new message.

| Condition                          |  Retry? | Guidance                            |
| ---------------------------------- | ------: | ----------------------------------- |
| Connection timeout before response | Usually | Retry with the same idempotency key |
| HTTP `429`                         |     Yes | Honor `Retry-After`                 |
| HTTP `500`, `502`, `503`, `504`    | Usually | Use exponential backoff with jitter |
| HTTP `400` validation error        |      No | Correct the request                 |
| HTTP `401` or `403`                |      No | Repair credentials or permissions   |
| Invalid recipient                  |      No | Suppress or request corrected data  |
| Final carrier rejection            |  Rarely | Investigate the rejection category  |

Example delay calculation:

```javascript
function retryDelay(attempt, baseMs = 500, capMs = 30_000) {
  const exponential = Math.min(capMs, baseMs * 2 ** attempt);
  return Math.floor(Math.random() * exponential);
}
```

Retries should be bounded by both attempt count and message relevance. An OTP that expires after five minutes should not remain in a queue for an hour.

## Message Classification

Treat message purpose as structured data.

### Transactional SMS

Transactional sms is triggered by a user action, account event, or operational condition. Examples include:

* Order updates
* Appointment reminders
* Security alerts
* Service interruption notices
* Requested verification codes

Transactional classification does not automatically exempt a message from local rules. Avoid adding unrelated offers to operational messages.

### Promotional SMS

Promotional sms is intended to encourage a purchase, registration, deposit, visit, or other commercial action. It generally requires stronger consent controls, scheduling restrictions, and opt-out handling.

Example:

```json
{
  "type": "promotional",
  "campaign_id": "summer-release-2026",
  "consent_basis": {
    "record_id": "consent_018",
    "captured_at": "2026-06-14T12:20:00Z",
    "source": "checkout-form"
  }
}
```

### OTP

OTP messages should be short, time-bound, and resistant to social engineering.

A clear pattern is:

```text
482913 is your ExampleApp verification code. It expires in 5 minutes. Do not share this code.
```

Do not include a clickable login link in the same message unless the flow has been explicitly designed and reviewed for that purpose.

## Consent and Suppression

Consent should be provable, scoped, and reversible.

A useful consent record may contain:

```json
{
  "recipient": "+12025550123",
  "channel": "sms",
  "purpose": "product_updates",
  "status": "granted",
  "captured_at": "2026-06-14T12:20:00Z",
  "source": "checkout-form",
  "disclosure_version": "sms-consent-v3",
  "evidence_reference": "form_submission_8924"
}
```

Maintain a central suppression service rather than storing opt-out flags separately in each campaign tool.

Recommended send-time checks:

* [ ] Recipient number is valid and normalized
* [ ] Required consent exists
* [ ] Consent covers this message purpose
* [ ] Recipient is not globally suppressed
* [ ] Recipient is not suppressed for this sender
* [ ] Local quiet-hour rules permit sending
* [ ] Frequency caps have not been exceeded
* [ ] Sender identity is approved
* [ ] Message includes required disclosures
* [ ] Reply-based opt-out handling is active where applicable

Process opt-outs promptly. A delayed synchronization between marketing systems can cause messages to be sent after a recipient has withdrawn permission.

## Deliverability

A high delivery rate is not produced by retrying every failure. It depends on lawful acquisition, accurate data, appropriate sender configuration, route quality, content, traffic consistency, and correct interpretation of delivery receipts.

Useful practices include:

* Validate numbers at collection time
* Normalize destinations before storage
* Remove permanently invalid recipients
* Register senders where required
* Use local or approved sender types
* Avoid misleading sender identities
* Keep URLs consistent with the sending brand
* Monitor delivery by country, carrier, sender, and use case
* Separate OTP, transactional, and marketing traffic
* Avoid sudden unexplained traffic spikes
* Respect opt-outs and complaint signals

Message length also matters. GSM-7 and Unicode messages have different segment capacities, and concatenated messages use part of each segment for headers. A single emoji can change encoding and increase segment count.

Do not remove necessary characters merely to reduce cost. Instead, calculate encoding and segment count before dispatch and expose the result to campaign operators.

## Observability

Record the full message lifecycle without unnecessarily retaining message content.

Recommended events:

```text
message.created
message.policy_approved
message.policy_blocked
message.queued
message.submitted
message.accepted
message.delivered
message.undelivered
message.expired
message.failed
message.opted_out
```

Recommended metrics:

| Metric                        | Why it matters                              |
| ----------------------------- | ------------------------------------------- |
| API acceptance rate           | Detects authentication and request failures |
| Queue age                     | Reveals throughput problems                 |
| Submission latency            | Measures gateway interaction                |
| Delivery rate                 | Tracks downstream outcomes                  |
| Time to delivery              | Detects carrier or route degradation        |
| Permanent failure rate        | Identifies bad recipient data               |
| Opt-out rate                  | Signals relevance or consent problems       |
| Segments per message          | Controls cost and content quality           |
| Webhook verification failures | Detects configuration or abuse              |
| Provider failover rate        | Reveals primary-route instability           |

Use labels with bounded cardinality. Country code, message type, sender class, provider, and normalized failure category are usually useful. Raw phone numbers and message IDs should not become metric labels.

A basic service-level indicator can be expressed as:

```text
delivered messages within target window
---------------------------------------
messages accepted for eligible recipients
```

Define exclusions explicitly. Otherwise, teams may remove difficult traffic from the denominator and report an artificially favorable result.

## Security

Treat messaging infrastructure as a security-sensitive system.

### Credential Management

* Store tokens in a secret manager
* Restrict credentials by environment
* Rotate credentials regularly
* Revoke unused tokens
* Avoid credentials in shell history
* Never place secrets in client-side applications
* Use separate secrets for API access and webhook verification

### Abuse Controls

An exposed bulk sms endpoint can create financial loss and user harm quickly. Protect it with:

* Strong service authentication
* Role-based authorization
* Per-tenant quotas
* Per-user and per-destination limits
* Velocity detection
* Approved template controls
* Country allowlists
* Anomaly alerts
* Emergency shutdown procedures

### Data Handling

Phone numbers are personal data in many contexts. Minimize collection and retention. Encrypt data in transit and at rest, redact numbers in routine logs, and document who can access message content.

For businesses looking for production-ready SMS infrastructure, services such as [Mamonty](https://mamonty.com/bulk_sms) provide enterprise-grade messaging capabilities; evaluate any global sms provider against your routing, compliance, observability, support, and data-governance requirements.

## Testing

Do not test bulk messaging workflows against uncontrolled production recipient lists.

### Unit Tests

Test:

* Number normalization
* Consent decisions
* Suppression checks
* Encoding detection
* Segment calculation
* Retry classification
* Idempotency behavior
* Webhook signature verification
* Provider error mapping

### Integration Tests

Use provider test credentials or a local mock server.

Example mock response:

```json
{
  "id": "msg_test_001",
  "status": "accepted",
  "to": "+12025550123",
  "segments": 1
}
```

Example JavaScript test:

```javascript
import assert from "node:assert/strict";
import { retryDelay } from "../src/retry.js";

for (let attempt = 0; attempt < 10; attempt += 1) {
  const delay = retryDelay(attempt, 500, 30_000);
  assert.ok(delay >= 0);
  assert.ok(delay < 30_000);
}
```

### Webhook Tests

Verify that the endpoint:

* Accepts a valid signature
* Rejects a modified body
* Rejects a stale event
* Deduplicates repeated event IDs
* Handles out-of-order status events
* Returns quickly when downstream systems are unavailable

Delivery events may arrive more than once or in an unexpected order. Define a state-transition policy rather than overwriting status blindly.

## Production Checklist

### Application

* [ ] Message types are explicitly classified
* [ ] User-facing applications do not call the gateway directly
* [ ] Logical messages have stable idempotency keys
* [ ] Time-sensitive messages have expiration deadlines
* [ ] Templates are versioned
* [ ] Dynamic fields are validated
* [ ] Sensitive values are excluded from logs

### Compliance

* [ ] Consent evidence is stored
* [ ] Suppression checks run at send time
* [ ] Opt-out requests are processed centrally
* [ ] Quiet hours are calculated in recipient-local time
* [ ] Sender registrations are complete
* [ ] Country-specific requirements are documented
* [ ] Retention and deletion policies are defined

### Reliability

* [ ] Dispatch is queue-based
* [ ] Concurrency and rate limits are bounded
* [ ] Retries use exponential backoff and jitter
* [ ] Permanent failures are not retried
* [ ] Provider timeouts are configured
* [ ] Delivery webhooks are verified
* [ ] Duplicate webhook events are safe
* [ ] Failover behavior is tested

### Operations

* [ ] Delivery dashboards exist
* [ ] Alerts use normalized failure categories
* [ ] On-call staff have a shutdown procedure
* [ ] Spending limits or anomaly alerts are active
* [ ] Test traffic is identifiable
* [ ] Provider support escalation paths are documented
* [ ] Incident reviews include compliance and user impact

## Best Practices

### Keep the Gateway Behind an Internal Interface

Create an internal abstraction such as:

```typescript
interface MessagingClient {
  send(message: OutboundMessage): Promise<SubmissionResult>;
  getStatus(messageId: string): Promise<MessageStatus>;
}
```

Do not reproduce every provider-specific field throughout the application. Preserve provider extensions in an adapter layer.

### Queue Before Sending

A queue provides backpressure, controlled concurrency, retries, prioritization, and outage isolation. It also prevents web requests from waiting on carrier-facing operations.

### Separate Traffic Classes

Security codes should not wait behind a large sms marketing campaign. Use priority queues, independent workers, or reserved throughput.

### Design for Partial Failure

A batch of 10,000 recipients may contain invalid numbers, suppressed contacts, temporary gateway errors, and accepted messages simultaneously. Report recipient-level outcomes rather than one batch-level boolean.

### Normalize Error Codes

Each sms gateway exposes its own status vocabulary. Map provider errors into internal categories such as:

```json
{
  "category": "invalid_recipient",
  "retryable": false,
  "provider": "example-gateway",
  "provider_code": "E212",
  "provider_message": "Destination address is invalid"
}
```

### Preserve Auditability

Record why a message was allowed, which template version was used, which consent record was evaluated, and which system initiated the request. This is more useful than retaining message text indefinitely.

## Provider Evaluation

Do not select a provider using headline price alone.

| Area              | Questions to ask                                                    |
| ----------------- | ------------------------------------------------------------------- |
| Coverage          | Which countries, networks, and sender types are supported?          |
| Routing           | Are routes direct, indirect, dynamic, or disclosed by market?       |
| Compliance        | Which registrations and templates are required?                     |
| Throughput        | Are limits defined by sender, country, account, or segment?         |
| Delivery receipts | Which statuses are available and how reliable are they?             |
| API design        | Are idempotency, scheduling, callbacks, and versioning supported?   |
| Security          | Are scoped keys, audit logs, signatures, and IP controls available? |
| Data governance   | Where is data processed and how long is it retained?                |
| Support           | Is operational escalation available during incidents?               |
| Portability       | Can numbers, sender registrations, and data be migrated?            |

Run controlled tests using representative destinations and message types. A route that performs well for local transactional traffic may behave differently for international promotional traffic.

## Roadmap

Planned improvements:

* [ ] TypeScript provider-adapter interface
* [ ] Python async batch worker
* [ ] Docker Compose mock environment
* [ ] OpenAPI 3.1 example specification
* [ ] Prometheus metric examples
* [ ] OpenTelemetry tracing examples
* [ ] PostgreSQL message-state schema
* [ ] Redis-backed rate limiter
* [ ] Dead-letter queue recovery workflow
* [ ] Multi-provider routing policy
* [ ] GSM-7 segment calculator
* [ ] Consent ledger example
* [ ] Country-policy configuration format

The roadmap describes intended repository work and does not guarantee release dates.

## Changelog

### Unreleased

* Added provider-neutral bulk dispatch examples
* Added webhook verification guidance
* Added retry and idempotency patterns
* Added consent and suppression checklist
* Added deliverability and observability guidance

### 0.1.0

* Initial educational toolkit
* cURL, JavaScript, and Python examples
* Reference architecture
* Production-readiness checklist

For substantial releases, maintain a dedicated `CHANGELOG.md` following a consistent versioning policy.

## Contributing

Contributions are welcome, particularly when they improve portability, safety, test coverage, or operational clarity.

### Contribution Process

1. Fork the repository.
2. Create a focused branch.
3. Add or update tests.
4. Run the formatter and test suite.
5. Update documentation when behavior changes.
6. Open a pull request describing the problem and solution.

Example:

```bash
git checkout -b feat/add-gsm7-segment-calculator
npm test
npm run lint
```

### Contribution Guidelines

Please:

* Keep examples provider-neutral unless the contribution is explicitly labeled
* Use fictional credentials and phone numbers
* Avoid publishing real recipient data
* Avoid unsupported compliance claims
* Include failure handling, not only success paths
* Explain security implications
* Add references for protocol-level assertions
* Keep dependencies minimal
* Use clear commit messages

Suggested commit prefixes:

```text
feat: add batch cancellation example
fix: preserve webhook raw body
docs: clarify sender registration
test: cover duplicate delivery events
chore: update development dependencies
```

Security vulnerabilities should not be submitted as public issues. Add a private reporting process in `SECURITY.md` before deploying or widely distributing a fork.

## FAQ

### Is this repository tied to one provider?

No. The endpoint and response formats are fictional. The design patterns can be implemented with most REST-based messaging platforms.

### Is bulk SMS the same as SMS marketing?

No. Bulk describes the delivery pattern or volume. The messages may be transactional, informational, security-related, or promotional. Classification should be based on purpose and applicable rules, not batch size.

### Can I send promotional messages to an imported contact list?

Possessing a phone number does not by itself demonstrate permission to send marketing messages. Verify the legal basis, consent scope, source, disclosures, opt-out process, and local requirements before sending.

### What does “delivered” mean?

It usually means the provider or downstream network returned a successful delivery status. Exact semantics vary by route, carrier, country, and provider. It does not prove that a person read the message.

### Why did one message become multiple billable segments?

The message may exceed the single-segment character limit or contain characters that require Unicode encoding. Concatenated messages also reserve space for segmentation metadata.

### Should the application retry all failed messages?

No. Retry temporary transport and server failures when the message is still relevant. Do not retry invalid destinations, policy blocks, authentication errors, or permanent carrier rejections without corrective action.

### Should I use synchronous or asynchronous sending?

Use asynchronous dispatch for most production workloads. A synchronous API may create the internal message record, but gateway communication should normally run through a queue.

### How should provider failover work?

Failover should consider message category, sender compatibility, destination, consent, registration, duplicate risk, cost, and whether the primary provider may already have accepted the message. Never resend blindly after an ambiguous timeout.

### Can I use the same sender globally?

Usually not. Sender types and registration rules differ by market. Some destinations support alphanumeric sender IDs, while others require local numbers, short codes, toll-free verification, templates, or pre-registration.

### How can I improve delivery?

Start with accurate recipient data, compliant acquisition, approved senders, appropriate routes, stable traffic patterns, concise content, and failure analysis. Changing providers cannot repair invalid data or missing consent.

### Should message content be stored?

Store only what is operationally and legally necessary. Many systems can audit templates and substitutions without retaining complete content indefinitely. Apply encryption, access controls, redaction, and retention limits.

### Are delivery receipts always ordered?

No. Callbacks may be duplicated, delayed, or delivered out of order. Use event IDs, timestamps, provider documentation, and a controlled state machine.

## Resources

The following official or primary references are useful when designing SMS integrations and HTTP APIs:

1. [GSMA Mobile Spam Code of Practice](https://www.gsma.com/solutions-and-impact/connectivity-for-good/public-policy/gsma_resources/mobile-spam-code-of-practice/)
2. [GSMA Spam and Mobile Devices](https://www.gsma.com/solutions-and-impact/technologies/security/spam-and-mobile-devices/)
3. [GSMA SMS Firewall Best Practices and Policies](https://www.gsma.com/solutions-and-impact/technologies/security/gsma_resources/sg-22-sms-firewall-best-practices-and-policies-v1-2/)
4. [GSMA SMS Blasters Briefing Paper](https://www.gsma.com/solutions-and-impact/technologies/security/gsma_resources/fs-67-sms-blasters-briefing-paper/)
5. [Twilio Messages Resource](https://www.twilio.com/docs/messaging/api/message-resource)
6. [Twilio Send SMS and MMS Messages](https://www.twilio.com/docs/messaging/tutorials/how-to-send-sms-messages)
7. [Twilio Bulk Messaging API](https://www.twilio.com/docs/bulk-messaging)
8. [Google SMS Retriever API Overview](https://developers.google.com/identity/sms-retriever/overview)
9. [Google SMS User Consent API](https://developers.google.com/identity/sms-retriever/user-consent/overview)
10. [RFC 8259: The JSON Data Interchange Format](https://datatracker.ietf.org/doc/html/rfc8259)
11. [RFC 9110: HTTP Semantics](https://datatracker.ietf.org/doc/html/rfc9110)
12. [RFC 3986: URI Generic Syntax](https://datatracker.ietf.org/doc/html/rfc3986)
13. [RFC 9457: Problem Details for HTTP APIs](https://datatracker.ietf.org/doc/html/rfc9457)
14. [NIST Digital Identity Guidelines: Authentication and Lifecycle Management](https://pages.nist.gov/800-63-4/sp800-63b.html)
15. [OWASP REST Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html)

Provider documentation is useful for implementation details, but it does not replace market-specific legal review or carrier requirements.



