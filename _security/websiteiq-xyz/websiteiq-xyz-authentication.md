---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: websiteiq-xyz-checks-api-openapi.yml
  format: yaml
  label: WebsiteIQ Checks API
  slug: websiteiq-xyz-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/websiteiq-xyz/openapi/websiteiq-xyz-checks-api-openapi.yml
- filename: websiteiq-xyz-contact-api-openapi.yml
  format: yaml
  label: WebsiteIQ Contact API
  slug: websiteiq-xyz-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/websiteiq-xyz/openapi/websiteiq-xyz-contact-api-openapi.yml
- filename: websiteiq-xyz-estimate-api-openapi.yml
  format: yaml
  label: WebsiteIQ Estimate API
  slug: websiteiq-xyz-estimate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/websiteiq-xyz/openapi/websiteiq-xyz-estimate-api-openapi.yml
- filename: websiteiq-xyz-health-api-openapi.yml
  format: yaml
  label: WebsiteIQ Health API
  slug: websiteiq-xyz-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/websiteiq-xyz/openapi/websiteiq-xyz-health-api-openapi.yml
- filename: websiteiq-xyz-intake-api-openapi.yml
  format: yaml
  label: WebsiteIQ Intake API
  slug: websiteiq-xyz-intake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/websiteiq-xyz/openapi/websiteiq-xyz-intake-api-openapi.yml
- filename: websiteiq-xyz-paid-audits-api-openapi.yml
  format: yaml
  label: WebsiteIQ Paid Audits API
  slug: websiteiq-xyz-paid-audits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/websiteiq-xyz/openapi/websiteiq-xyz-paid-audits-api-openapi.yml
- filename: websiteiq-xyz-report-api-openapi.yml
  format: yaml
  label: WebsiteIQ Report API
  slug: websiteiq-xyz-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/websiteiq-xyz/openapi/websiteiq-xyz-report-api-openapi.yml
- filename: websiteiq-xyz-stats-api-openapi.yml
  format: yaml
  label: WebsiteIQ Stats API
  slug: websiteiq-xyz-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/websiteiq-xyz/openapi/websiteiq-xyz-stats-api-openapi.yml
- filename: websiteiq-xyz-status-api-openapi.yml
  format: yaml
  label: WebsiteIQ Status API
  slug: websiteiq-xyz-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/websiteiq-xyz/openapi/websiteiq-xyz-status-api-openapi.yml
- filename: websiteiq-xyz-websiteiq-audit-api-api-openapi.yml
  format: yaml
  label: WebsiteIQ WebsiteIQ Audit API
  slug: websiteiq-xyz-websiteiq-audit-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/websiteiq-xyz/openapi/websiteiq-xyz-websiteiq-audit-api-api-openapi.yml
- filename: websiteiq-xyz-x402-api-openapi.yml
  format: yaml
  label: WebsiteIQ X402 API
  slug: websiteiq-xyz-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/websiteiq-xyz/openapi/websiteiq-xyz-x402-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: WebsiteIQ Authentication
name_suffix: Authentication
oauth_flows: []
overview: WebsiteIQ secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: WebsiteIQ
provider_slug: websiteiq-xyz
scheme_count: 1
schemes:
- description: Returned once when an audit is created. Bearer authorization and the access query parameter are also supported for report links.
  in: header
  name: AuditAccessToken
  parameter: X-WebsiteIQ-Access-Token
  sources:
  - openapi/websiteiq-xyz-openapi.json
  type: apiKey
slug: websiteiq-xyz-authentication
source_filename: websiteiq-xyz-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/websiteiq-xyz-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: AuditAccessToken\n  type: apiKey\n  in: header\n  parameter: X-WebsiteIQ-Access-Token\n  description: Returned once when an audit is created. Bearer authorization and the access query\n    parameter are also supported for report links.\n  sources:\n  - openapi/websiteiq-xyz-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/websiteiq-xyz/authentication/websiteiq-xyz-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- SEO
- Auditing
- Technical
- Machine-Discovery
---
