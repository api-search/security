---
anonymous_access: false
api_key_in: []
api_specs:
- filename: esqcopilot-com-analytics-api-openapi.yml
  format: yaml
  label: ESQ Matching Engine Analytics API
  slug: esqcopilot-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esqcopilot-com/openapi/esqcopilot-com-analytics-api-openapi.yml
- filename: esqcopilot-com-attorneys-api-openapi.yml
  format: yaml
  label: ESQ Matching Engine Attorneys API
  slug: esqcopilot-com-attorneys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esqcopilot-com/openapi/esqcopilot-com-attorneys-api-openapi.yml
- filename: esqcopilot-com-availability-api-openapi.yml
  format: yaml
  label: ESQ Matching Engine Availability API
  slug: esqcopilot-com-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esqcopilot-com/openapi/esqcopilot-com-availability-api-openapi.yml
- filename: esqcopilot-com-contact-requests-api-openapi.yml
  format: yaml
  label: ESQ Matching Engine Contact Requests API
  slug: esqcopilot-com-contact-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esqcopilot-com/openapi/esqcopilot-com-contact-requests-api-openapi.yml
- filename: esqcopilot-com-events-api-openapi.yml
  format: yaml
  label: ESQ Matching Engine Events API
  slug: esqcopilot-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esqcopilot-com/openapi/esqcopilot-com-events-api-openapi.yml
- filename: esqcopilot-com-feedback-api-openapi.yml
  format: yaml
  label: ESQ Matching Engine Feedback API
  slug: esqcopilot-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esqcopilot-com/openapi/esqcopilot-com-feedback-api-openapi.yml
- filename: esqcopilot-com-health-api-openapi.yml
  format: yaml
  label: ESQ Matching Engine Health API
  slug: esqcopilot-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esqcopilot-com/openapi/esqcopilot-com-health-api-openapi.yml
- filename: esqcopilot-com-legal-help-api-openapi.yml
  format: yaml
  label: ESQ Matching Engine Legal Help API
  slug: esqcopilot-com-legal-help-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esqcopilot-com/openapi/esqcopilot-com-legal-help-api-openapi.yml
- filename: esqcopilot-com-listing-criteria-api-openapi.yml
  format: yaml
  label: ESQ Matching Engine Listing Criteria API
  slug: esqcopilot-com-listing-criteria-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esqcopilot-com/openapi/esqcopilot-com-listing-criteria-api-openapi.yml
- filename: esqcopilot-com-listing-reports-api-openapi.yml
  format: yaml
  label: ESQ Matching Engine Listing Reports API
  slug: esqcopilot-com-listing-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esqcopilot-com/openapi/esqcopilot-com-listing-reports-api-openapi.yml
- filename: esqcopilot-com-matches-api-openapi.yml
  format: yaml
  label: ESQ Matching Engine Matches API
  slug: esqcopilot-com-matches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esqcopilot-com/openapi/esqcopilot-com-matches-api-openapi.yml
- filename: esqcopilot-com-mcp-api-openapi.yml
  format: yaml
  label: ESQ Matching Engine MCP API
  slug: esqcopilot-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esqcopilot-com/openapi/esqcopilot-com-mcp-api-openapi.yml
- filename: esqcopilot-com-preferences-api-openapi.yml
  format: yaml
  label: ESQ Matching Engine Preferences API
  slug: esqcopilot-com-preferences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esqcopilot-com/openapi/esqcopilot-com-preferences-api-openapi.yml
- filename: esqcopilot-com-pricing-api-openapi.yml
  format: yaml
  label: ESQ Matching Engine Pricing API
  slug: esqcopilot-com-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esqcopilot-com/openapi/esqcopilot-com-pricing-api-openapi.yml
- filename: esqcopilot-com-ready-api-openapi.yml
  format: yaml
  label: ESQ Matching Engine Ready API
  slug: esqcopilot-com-ready-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esqcopilot-com/openapi/esqcopilot-com-ready-api-openapi.yml
- filename: esqcopilot-com-referrals-api-openapi.yml
  format: yaml
  label: ESQ Matching Engine Referrals API
  slug: esqcopilot-com-referrals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esqcopilot-com/openapi/esqcopilot-com-referrals-api-openapi.yml
- filename: esqcopilot-com-search-api-openapi.yml
  format: yaml
  label: ESQ Matching Engine Search API
  slug: esqcopilot-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/esqcopilot-com/openapi/esqcopilot-com-search-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: ESQ Matching Engine Authentication
name_suffix: Authentication
oauth_flows: []
overview: ESQ Matching Engine secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: ESQ Matching Engine
provider_slug: esqcopilot-com
scheme_count: 1
schemes:
- description: API key issued by ESQ Matching Engine (alc_...)
  name: bearer
  scheme: bearer
  sources:
  - openapi/esqcopilot-com-openapi.json
  - openapi/esqcopilot-com-openapi.yml
  type: http
slug: esqcopilot-com-authentication
source_filename: esqcopilot-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-29'\nmethod: derived\nsource: openapi/esqcopilot-com-openapi.json, openapi/esqcopilot-com-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: API key issued by ESQ Matching Engine (alc_...)\n  sources:\n  - openapi/esqcopilot-com-openapi.json\n  - openapi/esqcopilot-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/esqcopilot-com/authentication/esqcopilot-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- LegalTech
- SearchEngine
- AI
- OpenLegalIntake
---
