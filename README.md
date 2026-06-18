[Federal Register Intelligence](https://apify.com/benthepythondev/federal-register-intelligence?fpr=data)

Extract US federal government regulations, rules, notices, and proposed regulations from the official Federal Register API.

## What data can you get?

- **Recent Regulations**: Latest rules, notices, and proposed regulations
- **Keyword Search**: Find regulations by topic (climate, crypto, healthcare, etc.)
- **Public Inspection**: Upcoming regulations before official publication
- **Agency Directory**: Complete list of federal agencies

## Document Types

- **Rule**: Final rules and regulations
- **Proposed Rule**: Regulations open for public comment
- **Notice**: Agency announcements and meeting notices
- **Presidential Document**: Executive orders and proclamations

## Output Data

Each document includes:

- `document_number` - Unique Federal Register ID
- `title` - Document title
- `type` - Rule, Proposed Rule, Notice, Presidential Document
- `abstract` - Summary of the regulation
- `publication_date` - Date published
- `agencies` - Issuing agencies
- `html_url` - Link to full document
- `pdf_url` - PDF download link
- `effective_on` - When rule takes effect
- `comments_close_on` - Public comment deadline
- `docket_ids` - Related docket numbers
- `cfr_references` - Code of Federal Regulations citations

## Use Cases

- **Compliance Monitoring**: Track regulations affecting your industry
- **Legal Research**: Find proposed and final rules
- **Policy Analysis**: Monitor government regulatory activity
- **Lobbying/Advocacy**: Identify comment periods for proposed rules
- **Financial Services**: Track SEC, CFTC, banking regulations
- **Healthcare**: Monitor FDA, CMS, HHS regulations
- **Environmental**: Follow EPA rules and enforcement

## Example Output

```
{
  "document_number": "2025-21736",
  "title": "Clean Air Act Standards Update",
  "type": "Proposed Rule",
  "abstract": "EPA proposes updated emission standards...",
  "publication_date": "2025-12-02",
  "agencies": ["Environmental Protection Agency"],
  "comments_close_on": "2026-02-01",
  "effective_on": null
}
```

## Pricing

$0.002 per document (PAY_PER_RESULT)