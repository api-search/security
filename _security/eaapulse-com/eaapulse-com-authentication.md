---
anonymous_access: false
api_key_in: []
api_specs:
- filename: eaapulse-com-badge-api-openapi.yml
  format: yaml
  label: EAAPulse Badge API
  slug: eaapulse-com-badge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eaapulse-com/openapi/eaapulse-com-badge-api-openapi.yml
- filename: eaapulse-com-check-api-openapi.yml
  format: yaml
  label: EAAPulse Check API
  slug: eaapulse-com-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eaapulse-com/openapi/eaapulse-com-check-api-openapi.yml
- filename: eaapulse-com-scan-api-openapi.yml
  format: yaml
  label: EAAPulse Scan API
  slug: eaapulse-com-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eaapulse-com/openapi/eaapulse-com-scan-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: none
name: EAAPulse Authentication
name_suffix: Authentication
oauth_flows: []
overview: EAAPulse declares 0 security scheme(s) across its OpenAPI definitions.
provider_name: EAAPulse
provider_slug: eaapulse-com
scheme_count: 0
schemes: []
slug: eaapulse-com-authentication
source_filename: eaapulse-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: 'generated: ''2026-12-24''

  method: none

  source: https://eaapulse.com/llms.txt

  docs: https://eaapulse.com/ci-templates

  schemes: []

  note: ''The OpenAPI declares no securitySchemes. The docs describe the API as keyless: "Keyless Public Check API (CORS *)" (llms.txt) and "Zero API keys required for single-target checks." (ci-templates). A live GET /api/check?url=https://example.com returned 200 application/json with access-control-allow-origin: * and no credentials on 2026-12-24. Paid plans are bought and managed through Polar.sh checkout; no API key for them is documented.''

  '
source_yaml_url: https://artifacts.apis.io/eaapulse-com/authentication/eaapulse-com-authentication.yml
summary_line: 0 schemes
tags:
- Company
- Accessibility
- WCAG
- European Accessibility Act
- Compliance
- Web Scanning
- Monitoring
---
