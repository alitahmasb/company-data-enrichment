# Data Quality Rules

This document defines the rules used to validate, clean, normalize, and enrich the company dataset.

## 1. Schema Validation

Each record should contain the following fields:

- Company Name
- Website
- Country
- Industry
- Description

A record with a missing company name is considered invalid.

## 2. Missing Data Detection

Missing values should be identified for:

- Website
- Country
- Industry
- Description

Missing values are not automatically replaced unless a reliable enrichment source is available.

## 3. Website Normalization

Website values should be normalized into a consistent format.

Examples:

```text
www.microsoft.com
https://www.microsoft.com
https://microsoft.com/

Normalized form:

https://microsoft.com

The following operations may be applied:

Add the https:// scheme when missing
Remove the www. prefix
Remove trailing slashes
Detect malformed URLs
4. Country Normalization

Country names should be converted into a standard format.

Examples:

USA
US
U.S.
U.S.A.
United States of America

Normalized form:

United States
5. Industry Normalization

Similar industry values should be mapped to a standard classification.

Examples:

Tech
Technology
IT

Possible normalized value:

Technology
6. Duplicate Detection

Potential duplicate records should be detected using:

Normalized website
Normalized company name
Known company aliases

Duplicate records should be reviewed before removal.

7. Invalid and Test Record Detection

Records may be flagged when they contain:

Malformed URLs
Invalid domains
Placeholder data
Test or sample company names

Examples:

Invalid Company
Test Company
Example Startup

These records should not be silently deleted. They should be assigned an explicit quality status.

8. Data Quality Status

Each processed record should receive one of the following statuses:

Valid
Incomplete
Invalid
Duplicate
Needs Review
9. Data Enrichment

Missing information may be enriched using reliable public sources.

Potential enrichment fields:

Country
Industry
Company Description

All enriched values should be traceable to a source.
