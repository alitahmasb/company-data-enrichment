# Output Schema

This document defines the structure of the processed company dataset.

## Output Fields

| Field | Description |
|---|---|
| company_name | Normalized company name |
| website | Normalized website URL |
| country | Standardized country name |
| industry | Normalized industry classification |
| description | Company description |
| quality_status | Data quality result |
| duplicate_of | Reference to the primary company record if duplicate |
| enrichment_source | Source used for enriched data |
| notes | Additional validation or review notes |

## Quality Status Values

The following values may be assigned:

- Valid
- Incomplete
- Invalid
- Duplicate
- Needs Review

## Example

```csv
company_name,website,country,industry,description,quality_status,duplicate_of,enrichment_source,notes
Microsoft,https://microsoft.com,United States,Technology,Software and cloud services company,Valid,,,Normalized from multiple source records
