# API Spec: Apigee Proxy — Marketo REST API Integration
**Author:** Thomas Edmons, Platform and Digital Product Manager
**Status:** Completed
**Initiative:** Marketo + CRM Marketing Automation Platform (Q4 2022)
**Last Updated:** February 2026

---

## Table of Contents
1. [Overview](#overview)
2. [Background & Business Context](#background--business-context)
3. [Architecture](#architecture)
4. [Authentication & Security](#authentication--security)
5. [Endpoints](#endpoints)
6. [Request & Response Reference](#request--response-reference)
7. [Field Mapping](#field-mapping)
8. [Error Handling](#error-handling)
9. [Rate Limiting](#rate-limiting)
10. [MVP Scope](#mvp-scope)
11. [Out of Scope](#out-of-scope)
12. [Glossary](#glossary)

---

## Overview

This document defines the API specification for an Apigee proxy layer sitting between the FinTech platform's unauthenticated website and the Marketo REST API. The proxy abstracts Marketo credentials from consuming applications, enforces authentication via SSO, manages rate limiting, and transforms inbound form field payloads into the schema required by Marketo's Lead APIs.

The proxy is a focused component within a larger marketing automation initiative connecting inbound web activity to Marketo (Marketing Automation Platform) and onward to Salesforce (CRM) for lead management and sales team engagement.

**Base URL (Apigee Proxy):**
```
https://api.fintech-internal.com/v1/marketo
```

**Marketo REST Base URL (proxied — not called directly by consumers):**
```
https://{munchkin-id}.mktorest.com/rest/v1
```

---

## Background & Business Context

The Lending line of business identified a need to automate lead capture and marketing engagement to support growth goals. Prior to this initiative, the lead capture process was largely manual — form submissions were not systematically routed to marketing automation or CRM, resulting in:

- Leads going uncontacted due to disconnected manual processes
- Time wasted on manual administrative tasks
- Missed opportunities to engage prospects through the right channels at the right time
- Limited visibility into campaign performance and prospect behavior

The solution introduced Marketo as the Marketing Automation Platform (MAP), integrated with Salesforce CRM. The Apigee proxy was the critical integration layer enabling the FinTech platform's unauthenticated website — specifically the "Get Started" lead capture form on the Lending landing page — to securely submit lead data to Marketo without exposing Marketo credentials or requiring each consuming application to manage OAuth token lifecycle.

**Data flow:**
```
Site Visitor
    │
    ▼ Submits "Get Started" form
Unauthenticated Webpage (AEM / CMS Form)
    │
    ▼ POST /leads (field-mapped payload)
Apigee Proxy
    │  • SSO auth enforcement
    │  • Credential abstraction
    │  • Request transformation
    │  • Rate limiting
    │  • Error normalization
    ▼
Marketo REST API
    │  • Lead create / update
    │  • Munchkin behavior tracking
    ▼
Salesforce CRM
    │  • Lead management
    │  • Opportunity management
    ▼
Sales Team Engagement
```

---

## Architecture

### Why Apigee?

Calling the Marketo REST API directly from the unauthenticated website would require each consuming application to manage Marketo OAuth 2.0 client credentials and token refresh cycles — creating credential sprawl, inconsistent error handling, and a direct coupling between front-end form logic and a third-party API.

Apigee addresses these concerns by acting as a managed proxy layer with the following responsibilities:

| Concern | Without Apigee | With Apigee Proxy |
|---|---|---|
| Credential management | Each consumer manages Marketo OAuth tokens | Centralized — Apigee holds and refreshes Marketo credentials |
| Authentication | Inconsistent per consumer | Enforced via SSO at the proxy layer |
| Rate limiting | No enforcement — risk of Marketo API quota exhaustion | Managed centrally with configurable thresholds |
| Request transformation | Each consumer maps fields independently | Centralized field mapping from CMS form schema to Marketo schema |
| Error handling | Raw Marketo errors returned to consumers | Normalized error responses in standard format |

### Component Roles

**Unauthenticated Website (CMS):** Renders the "Get Started" lead capture form. On submission, posts form field data to the Apigee proxy endpoint. Form components are mapped to the proxy's expected request schema.

**Apigee Proxy:** Receives form submission payloads, enforces SSO authentication, transforms the field payload to Marketo's required schema, manages OAuth token lifecycle with Marketo, and forwards requests to the Marketo REST API.

**Marketo REST API:** Receives normalized lead data from the proxy. Creates or updates lead records. Munchkin tracking code captures behavioral data (page views, form interactions) independently on the client side.

**Salesforce CRM:** Receives qualified leads and opportunities from Marketo for sales team engagement, lead qualification, and opportunity management.

---

## Authentication & Security

### Consumer Authentication (Unauthenticated Website → Apigee)
Consumers authenticate to the Apigee proxy using **SSO (Single Sign-On)**. All requests to the proxy must include a valid SSO token in the Authorization header.

```
Authorization: Bearer {sso_token}
```

Requests without a valid SSO token will be rejected at the proxy layer with a `401 Unauthorized` response before any call is made to Marketo.

### Marketo Authentication (Apigee → Marketo)
Marketo uses **OAuth 2.0 Client Credentials** flow. Apigee manages the full token lifecycle:

1. Apigee holds the Marketo `client_id` and `client_secret` — these are never exposed to consumers
2. On the first request (or when the cached token has expired), Apigee requests a new access token from Marketo's identity endpoint
3. The token is cached and reused for subsequent requests within its validity window (typically 3600 seconds)
4. Token refresh is handled transparently — consumers do not need to manage or pass Marketo credentials

**Marketo Token Endpoint (internal — called by Apigee only):**
```
GET https://{munchkin-id}.mktorest.com/identity/oauth/token
  ?grant_type=client_credentials
  &client_id={client_id}
  &client_secret={client_secret}
```

### Security Summary
| Layer | Method | Managed By |
|---|---|---|
| Consumer → Apigee | SSO Bearer Token | SSO / Identity Platform |
| Apigee → Marketo | OAuth 2.0 Client Credentials | Apigee (centralized) |
| Marketo credentials | Stored in Apigee secure vault | Platform Engineering |

---

## Endpoints

### `POST /v1/marketo/leads`

Submits a lead record to Marketo. Creates a new lead if no matching record exists; updates the existing record if a match is found based on the configured lookup field (default: `email`).

**Full URL:**
```
POST https://api.fintech-internal.com/v1/marketo/leads
```

**Headers:**
```
Authorization: Bearer {sso_token}
Content-Type: application/json
```

**Behavior:**
- Apigee validates SSO token
- Apigee retrieves or refreshes Marketo OAuth token
- Apigee transforms the request payload from CMS form schema to Marketo field schema (see [Field Mapping](#field-mapping))
- Apigee forwards the transformed payload to `POST /rest/v1/leads.json` on the Marketo REST API
- Marketo creates or updates the lead record using `createOrUpdate` action
- Apigee returns a normalized response to the consumer

---

### `GET /v1/marketo/leads/{id}`

Retrieves a lead record from Marketo by Marketo lead ID. Used for validation and debugging during integration development.

**Full URL:**
```
GET https://api.fintech-internal.com/v1/marketo/leads/{id}
```

**Headers:**
```
Authorization: Bearer {sso_token}
```

**Path Parameters:**
| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | integer | ✅ | Marketo lead ID |

---

## Request & Response Reference

### POST /v1/marketo/leads — Request Body

```json
{
  "formId": "lending-get-started",
  "formVersion": "v2",
  "fields": {
    "firstName": "Jane",
    "lastName": "Smith",
    "emailAddress": "jane.smith@example.com",
    "phoneNumber": "555-867-5309",
    "productInterest": "personal-loan",
    "loanAmount": "15000",
    "creditRange": "good",
    "utmSource": "google",
    "utmMedium": "cpc",
    "utmCampaign": "lending-q4-2022",
    "pageUrl": "https://www.fintech.com/lending/get-started",
    "referrerUrl": "https://www.fintech.com/lending",
    "munchkinId": "abc123xyz"
  }
}
```

**Request Fields:**
| Field | Type | Required | Description |
|---|---|---|---|
| `formId` | string | ✅ | Identifier of the CMS form component submitting the lead |
| `formVersion` | string | ✅ | Version of the form — used for tracking schema changes |
| `fields.firstName` | string | ✅ | Lead first name |
| `fields.lastName` | string | ✅ | Lead last name |
| `fields.emailAddress` | string | ✅ | Lead email — primary lookup field for deduplication |
| `fields.phoneNumber` | string | ❌ | Lead phone number |
| `fields.productInterest` | string | ✅ | Product the lead expressed interest in |
| `fields.loanAmount` | string | ❌ | Requested loan amount (Lending-specific) |
| `fields.creditRange` | string | ❌ | Self-reported credit range |
| `fields.utmSource` | string | ❌ | UTM source from inbound traffic |
| `fields.utmMedium` | string | ❌ | UTM medium from inbound traffic |
| `fields.utmCampaign` | string | ❌ | UTM campaign from inbound traffic |
| `fields.pageUrl` | string | ✅ | Full URL of the page where the form was submitted |
| `fields.referrerUrl` | string | ❌ | Referring URL |
| `fields.munchkinId` | string | ✅ | Marketo Munchkin ID for behavioral tracking association |

---

### POST /v1/marketo/leads — Success Response

**Status: `200 OK`**

```json
{
  "status": "success",
  "leadId": 1234567,
  "action": "updated",
  "requestId": "req_8f3a2c19d4e7"
}
```

| Field | Type | Description |
|---|---|---|
| `status` | string | `success` or `error` |
| `leadId` | integer | Marketo lead ID of the created or updated record |
| `action` | string | `created` or `updated` — indicates whether a new lead was created or an existing record was updated |
| `requestId` | string | Unique request identifier for tracing and debugging |

---

### GET /v1/marketo/leads/{id} — Success Response

**Status: `200 OK`**

```json
{
  "status": "success",
  "lead": {
    "id": 1234567,
    "firstName": "Jane",
    "lastName": "Smith",
    "email": "jane.smith@example.com",
    "productInterest": "personal-loan",
    "createdAt": "2022-11-14T10:23:45Z",
    "updatedAt": "2022-11-14T10:23:45Z"
  }
}
```

---

## Field Mapping

The Apigee proxy transforms the CMS form field schema to Marketo's REST API field schema before forwarding the request. This transformation is handled centrally in the proxy — consuming applications use the CMS field names and do not need awareness of Marketo's internal field names.

| CMS Form Field | Marketo REST Field | Notes |
|---|---|---|
| `firstName` | `firstName` | Direct map |
| `lastName` | `lastName` | Direct map |
| `emailAddress` | `email` | Renamed — primary deduplication key |
| `phoneNumber` | `phone` | Renamed |
| `productInterest` | `productInterest__c` | Custom Marketo field |
| `loanAmount` | `requestedLoanAmount__c` | Custom Marketo field |
| `creditRange` | `selfReportedCreditRange__c` | Custom Marketo field |
| `utmSource` | `utm_source__c` | Custom Marketo field |
| `utmMedium` | `utm_medium__c` | Custom Marketo field |
| `utmCampaign` | `utm_campaign__c` | Custom Marketo field |
| `pageUrl` | `formPageURL__c` | Custom Marketo field — captured for campaign attribution |
| `referrerUrl` | `referrerURL__c` | Custom Marketo field |
| `munchkinId` | `_munchkinId` | Internal Marketo tracking field |

**Transformation rules:**
- All field names are mapped before the request reaches Marketo — consumers always use CMS field names
- Fields not present in the CMS payload are omitted from the Marketo request (not sent as null)
- `emailAddress` is used as the deduplication key — if a lead with the same email exists in Marketo, the record is updated rather than duplicated
- Custom fields (denoted `__c`) must be pre-configured in the Marketo instance before use

---

## Error Handling

The Apigee proxy normalizes errors from both the proxy layer and Marketo into a consistent response format. Consumers do not receive raw Marketo error codes.

### Error Response Format

```json
{
  "status": "error",
  "errorCode": "LEAD_SUBMISSION_FAILED",
  "errorMessage": "Failed to create or update lead record in Marketo.",
  "requestId": "req_8f3a2c19d4e7",
  "details": {
    "marketoErrorCode": "1004",
    "marketoErrorMessage": "Lead not found"
  }
}
```

### Error Code Reference

| HTTP Status | Error Code | Description |
|---|---|---|
| `400` | `INVALID_REQUEST` | Request payload is malformed or missing required fields |
| `401` | `UNAUTHORIZED` | SSO token is missing, expired, or invalid |
| `403` | `FORBIDDEN` | Authenticated consumer does not have permission to call this endpoint |
| `429` | `RATE_LIMIT_EXCEEDED` | Consumer has exceeded the configured rate limit threshold |
| `502` | `MARKETO_API_ERROR` | Marketo returned an error — details included in `details` object |
| `503` | `MARKETO_UNAVAILABLE` | Marketo API is unreachable or returned a timeout |
| `500` | `INTERNAL_ERROR` | Unexpected proxy error — escalate to Platform Engineering |

### Marketo-Specific Error Handling
Marketo API errors are captured by the proxy and returned in the `details` object of the error response. The proxy handles the following Marketo error scenarios specifically:

- **Token expiry:** Apigee detects a `601` (Access token invalid) or `602` (Access token expired) error from Marketo, transparently refreshes the token, and retries the request once before returning an error to the consumer
- **Duplicate lead:** Marketo's `createOrUpdate` action handles deduplication natively — no error is returned for existing leads; the record is updated
- **Field validation errors:** Marketo field-level errors (e.g. invalid email format) are surfaced in the `details` object with the specific field and error message

---

## Rate Limiting

The Apigee proxy enforces rate limiting at the consumer level to protect against Marketo API quota exhaustion. Marketo enforces a daily API call limit at the account level — the proxy distributes this budget across consumers.

| Limit | Threshold | Window |
|---|---|---|
| Requests per consumer | 100 | Per minute |
| Requests per consumer | 5,000 | Per day |

**Rate limit headers returned on every response:**
```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 87
X-RateLimit-Reset: 1668430800
```

When a consumer exceeds the rate limit, a `429 Too Many Requests` response is returned with the `RATE_LIMIT_EXCEEDED` error code and a `Retry-After` header indicating when the consumer may resume requests.

---

## MVP Scope

The following items were included in the Q4 2022 MVP delivery:

- [x] Apigee proxy instance setup on Google Cloud
- [x] Marketo OAuth 2.0 client credentials management and token refresh in Apigee
- [x] SSO authentication enforcement at the proxy layer
- [x] `POST /v1/marketo/leads` endpoint — create/update lead
- [x] Field mapping from CMS form schema to Marketo REST schema
- [x] Marketo error handling and normalization into standard error format
- [x] Rate limiting configuration
- [x] Marketo Munchkin tracking code setup on Lending landing pages
- [x] Hidden field submission via form (UTM parameters, page URL, referrer)
- [x] Access token regeneration handling
- [x] Connection of "Get Started" CTA form on Lending landing page to Apigee endpoint
- [x] Form tagging coordination with ETM and Marketing (pixels)

---

## Out of Scope

- Direct consumer access to Marketo REST API — all calls must route through the Apigee proxy
- Salesforce CRM integration spec — covered in a separate initiative document
- Marketo campaign configuration, nurture workflows, and email templates — owned by Marketing Operations
- Lead scoring configuration within Marketo — owned by Marketing
- Form versions for lines of business beyond Lending (healthcare, home improvement) — future enhancement
- `GET /v1/marketo/leads/{id}` in production consumer flows — available for integration development and debugging only

---

## Glossary

- **Apigee:** Google Cloud's API management platform used here as a proxy layer between the FinTech unauthenticated website and the Marketo REST API
- **Marketo:** Adobe's Marketing Automation Platform (MAP) used for lead capture, outbound campaigns, nurture workflows, and lead handoff to Salesforce
- **Munchkin:** Marketo's JavaScript tracking code embedded on web pages to capture behavioral data (page views, form interactions, clicks) and associate them with lead records
- **OAuth 2.0 Client Credentials:** An authentication flow where a service authenticates using a client ID and secret to obtain an access token — used by Marketo for API authentication
- **SSO (Single Sign-On):** Centralized authentication allowing consumers to authenticate once and access multiple services — enforced at the Apigee proxy layer for all inbound requests
- **Lead deduplication:** The process of identifying and merging duplicate lead records — handled by Marketo using email address as the primary lookup key
- **Custom field (`__c`):** A user-defined field in Marketo that extends the default lead schema — used here for product-specific and UTM attribution data
- **MAP (Marketing Automation Platform):** Software used to automate marketing tasks including email campaigns, lead scoring, and behavioral tracking — Marketo serves this role in this integration
- **CRM (Customer Relationship Management):** Software used to manage customer and prospect relationships — Salesforce serves this role, receiving qualified leads from Marketo
- **Rate limiting:** A mechanism that restricts the number of API requests a consumer can make within a defined time window — enforced by Apigee to protect Marketo API quota
