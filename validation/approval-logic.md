# Validation & Approval Logic

## Overview

Every lead passes through a multi-layer validation system before being approved for outreach. This prevents bad data, broken emails, and wasted credits.

## Layer 1: Enrichment Conditions

Every waterfall step has conditional run logic:

```
Run IF:
- Previous enrichment status = "completed"
- AND previous enrichment value = "" (empty)
```

This prevents:
- Redundant API calls (saves credits)
- Overwriting good data with worse data
- Running enrichments when work email is missing

## Layer 2: Data Validation

```javascript
IF(
  email != "" &&
  email CONTAINS "@" &&
  email_verified == "valid",
  "VALID",
  "INVALID"
)
```

## Layer 3: AI Output Validation

```javascript
IF(
  ai_personalized_opening != "" &&
  ai_personalized_opening != "NEEDS_REVIEW" &&
  ai_personalized_opening does not contain error markers,
  ai_personalized_opening,
  fallback_opening
)
```

## Layer 4: Domain Mismatch Detection

Catches cases where the enriched email domain doesn't match the company domain:

```javascript
IF(
  email_domain != company_domain &&
  email_domain is not a known subsidiary,
  "FLAGGED - Domain Mismatch",
  "OK"
)
```

## Layer 5: Content Quality Gates

```javascript
IF(
  word_count(full_email) > 50 &&
  word_count(full_email) < 200 &&
  subject_line != "" &&
  subject_line length < 50,
  "PASS",
  "FAIL - Content Quality"
)
```

## Layer 6: Final Approval Gate

```javascript
IF(
  email_validity == "VALID" &&
  full_email != "" &&
  LEN(full_email) > 100 &&
  LEN(full_email) < 500 &&
  subject_line != "" &&
  disqualification_check == "QUALIFIED" &&
  domain_mismatch == "OK" &&
  content_quality == "PASS",
  "APPROVED",
  "BLOCKED"
)
```

Only leads with `APPROVED` status push to the sequencer.

## Why 10+ Validation Checks?

Most Clay workflows have zero validation. They generate an email and push it. That means:
- Broken personalization gets sent ("Hi NEEDS_REVIEW...")
- Invalid emails waste sending reputation
- Competitors and existing customers get outreach
- Emails that are too long or too short go out

This system catches all of that before anything sends.
