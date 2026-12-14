# Feature 001: Program Submission Intake

| Field | Value |
| --- | --- |
| Status | Draft |
| Lines of business | D&O, Ocean Cargo |
| Owner (business) | Multinational underwriting |
| Analyst | Sagar Yerramshetty |
| Related | Issue #1, ADR-0001, `api/openapi.yaml` |

## 1. Purpose

Brokers submit multinational programs today by email with attachments. Underwriters re-key the data, check each country's local insurance rules by hand, and often discover missing information days later.
This feature captures a multinational submission in a structured form, validates it, checks each country's local policy requirement, and routes it to the right producing office underwriter.

## 2. Scope

**In scope:** new business submissions for D&O and Ocean Cargo programs; master policy and list of countries; per-country exposure data; document upload; validation; routing.
**Out of scope:** quoting, renewals, endorsements, claims (separate features).

## 3. Actors

| Actor | Goal |
| --- | --- |
| Broker | Submit a complete program once and see its status |
| PO underwriter | Receive complete, validated submissions in their queue |
| Underwriting assistant | Fix data issues and request missing items |
| Compliance | Rely on correct local-policy flags per country |

## 4. User stories

- **US-001-01:** As a broker, I want to submit a multinational program with all participating countries in one form, so that I don't send separate emails per country.
- **US-001-02:** As a PO underwriter, I want each submission to show which countries need a local admitted policy, so that I can plan issuing office instructions.
- **US-001-03:** As an underwriting assistant, I want incomplete submissions flagged with the exact missing items, so that I can request them from the broker in one message.
- **US-001-04:** As a broker, I want to see the status of my submission, so that I don't have to email for updates.

## 5. Workflow

```mermaid
flowchart LR
  A[Broker submits program] --> B{Validations pass?}
  B -- No --> C[Return to broker with missing items]
  C --> A
  B -- Yes --> D[Sanctions screening]
  D -- Hit --> E[Compliance review queue]
  D -- Clear --> F[Apply local policy rules per country]
  E -- Cleared --> F
  F --> G[Route to PO underwriter queue]
  G --> H[Status: Received]
```

## 6. Data requirements

| Field | Type | Required | Rule |
| --- | --- | --- | --- |
| programId | string | System | Generated, format `MNP-YYYY-NNNNN` |
| lineOfBusiness | enum | Yes | `DO` or `OCEAN_CARGO` |
| parentInsuredName | string | Yes | 2 to 200 characters |
| parentCountry | ISO 3166 alpha-2 | Yes | Valid country code |
| effectiveDate | date | Yes | Today or up to 120 days in the future |
| masterLimit | money | Yes | Greater than 0; currency ISO 4217 |
| countries[] | list | Yes | At least 1 country besides the parent's country |
| countries[].countryCode | ISO 3166 alpha-2 | Yes | No duplicates in the list |
| countries[].localEntityName | string | Yes | Name of the local subsidiary |
| countries[].exposureBasis | enum | Yes | D&O: `ASSETS` or `REVENUE`; Cargo: `ANNUAL_SHIPMENT_VALUE` |
| countries[].exposureAmount | money | Yes | Greater than 0 |
| countries[].requestedLocalLimit | money | No | Cannot exceed masterLimit after currency conversion |
| documents[] | file | Yes | D&O: financial statements; Cargo: shipment schedule |
| brokerId | string | System | From the signed-in broker |
| countries[].voyageRoutes | list | Cargo only | Origin and destination country codes |

## 7. Business rules

| ID | Rule |
| --- | --- |
| BR-001-01 | Each country is checked against the **territory rules table**. If the territory does not permit non-admitted cover for the line of business, set `localPolicyRequired = true`. |
| BR-001-02 | If the territory rules table has no entry for a country, set `localPolicyRequired = UNKNOWN` and route the submission to compliance review. |
| BR-001-03 | Convert every money amount to the master policy currency using the rate on the submission date, and store both values. |
| BR-001-04 | A requested local limit above the master limit (after conversion) is a validation error. |
| BR-001-05 | The parent insured and every local entity are screened against sanctions lists before routing. |
| BR-001-06 | Route to the PO underwriter by line of business and parent country, using the routing table. |
| BR-001-07 | Ocean Cargo submissions with any country on the restricted-voyage list go to referral. |

## 8. Exceptions

| ID | Situation | System response |
| --- | --- | --- |
| EX-001-01 | Required field missing | Do not accept; list every missing field in one message |
| EX-001-02 | Sanctions match | Hold submission; status `Compliance review`; notify compliance; broker sees `Under review` only |
| EX-001-03 | Unknown territory rule | Accept; status `Compliance review`; flag country |
| EX-001-04 | Exchange rate unavailable | Accept; flag for underwriter; retry conversion hourly |
| EX-001-05 | Duplicate submission (same parent, line and effective date within 30 days) | Warn the broker; allow submit with a reason |

## 9. Acceptance criteria

**AC-001-01: Complete submission is received**
```gherkin
Given a broker has entered all required fields for a D&O program with parent country US and countries GB and BR
When the broker submits the program
Then the system creates a program with status "Received"
And generates a programId in the format MNP-YYYY-NNNNN
And routes it to the D&O underwriter queue for US parents
```

**AC-001-02: Local policy flag is set from territory rules**
```gherkin
Given the territory rules table says BR does not permit non-admitted D&O cover
And GB permits non-admitted D&O cover
When a D&O program including BR and GB is submitted
Then BR has localPolicyRequired = true
And GB has localPolicyRequired = false
```

**AC-001-03: Missing items are listed together**
```gherkin
Given a submission is missing effectiveDate and the financial statements document
When the broker submits
Then the submission is not accepted
And the broker sees one message listing "effectiveDate" and "financial statements"
```

**AC-001-04: Local limit cannot exceed master limit**
```gherkin
Given a master limit of USD 10,000,000
And a requested local limit for GB of GBP 9,000,000
And the GBP to USD rate on the submission date is 1.27
When the broker submits
Then the system rejects the submission with error "Local limit for GB exceeds master limit"
```

**AC-001-05: Sanctions match holds the submission**
```gherkin
Given the local entity for a country matches a sanctions list entry
When the program is submitted
Then the status is "Compliance review"
And compliance is notified
And the broker sees status "Under review"
```

**AC-001-06: Unknown territory goes to compliance**
```gherkin
Given a country has no entry in the territory rules table
When the program is submitted
Then that country has localPolicyRequired = UNKNOWN
And the program status is "Compliance review"
```

**AC-001-07: **
Given an Ocean Cargo submission with a route to a restricted country, 
When submitted, 
Then the program goes to referral (this implements BR-001-07).

## 10. Non-functional requirements

- Validation response to the broker within 3 seconds.
- Every status change is logged with user, timestamp and reason (audit trail).
- Personal data stays in the region required by the territory's data rules.

## 11. Traceability

| Story | Rules | Acceptance criteria | API |
| --- | --- | --- | --- |
| US-001-01 | BR-001-03, BR-001-04 | AC-001-01, AC-001-04 | `POST /programs` |
| US-001-02 | BR-001-01, BR-001-02 | AC-001-02, AC-001-06 | `GET /programs/{programId}` |
| US-001-03 | - | AC-001-03 | `POST /programs` (400 response) |
| US-001-04 | BR-001-05 | AC-001-05 | `GET /programs/{programId}` |

## 12. Open questions

- [ ] Who owns the territory rules table, and how often is it updated? (Compliance)
- [ ] Which exchange-rate source is the system of record? (Finance)
- [ ] Should brokers see per-country local policy flags, or only underwriters? (Product)
- [ ] Is 120 days the right maximum lead time for effective dates? (Underwriting)
