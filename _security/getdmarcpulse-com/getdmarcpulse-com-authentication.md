---
anonymous_access: true
api_key_in: []
api_specs:
- filename: getdmarcpulse-com-badge-api-openapi.yml
  format: yaml
  label: DMARCPulse Badge API
  slug: getdmarcpulse-com-badge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getdmarcpulse-com/openapi/getdmarcpulse-com-badge-api-openapi.yml
- filename: getdmarcpulse-com-check-api-openapi.yml
  format: yaml
  label: DMARCPulse Check API
  slug: getdmarcpulse-com-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getdmarcpulse-com/openapi/getdmarcpulse-com-check-api-openapi.yml
- filename: getdmarcpulse-com-compare-api-openapi.yml
  format: yaml
  label: DMARCPulse Compare API
  slug: getdmarcpulse-com-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getdmarcpulse-com/openapi/getdmarcpulse-com-compare-api-openapi.yml
- filename: getdmarcpulse-com-live-audit-api-openapi.yml
  format: yaml
  label: DMARCPulse Live Audit API
  slug: getdmarcpulse-com-live-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getdmarcpulse-com/openapi/getdmarcpulse-com-live-audit-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: DMARCPulse Authentication
name_suffix: Authentication
oauth_flows: []
overview: DMARCPulse declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: DMARCPulse
provider_slug: getdmarcpulse-com
scheme_count: 1
schemes:
- description: 'The public check API needs no credentials. llms-full.txt says "Keyless Public Check API (CORS *): GET https://getdmarcpulse.com/api/check?domain=example.com". The OpenAPI 3.1 document declares no securitySchemes and no security requirement.'
  type: none
slug: getdmarcpulse-com-authentication
source_filename: getdmarcpulse-com-authentication.yml
source_heading: Authentication Profile
source_url: https://getdmarcpulse.com/llms-full.txt
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://getdmarcpulse.com/llms-full.txt\nsources:\n- https://getdmarcpulse.com/llms-full.txt\n- https://getdmarcpulse.com/openapi.json\n- https://getdmarcpulse.com/ci-templates\nschemes:\n- type: none\n  description: 'The public check API needs no credentials. llms-full.txt says \"Keyless Public Check API (CORS *): GET https://getdmarcpulse.com/api/check?domain=example.com\". The OpenAPI 3.1 document declares no securitySchemes and no security requirement.'\ncors: '*'\nnote: 'Paid monitoring plans (Starter, Agency) are billed through Polar.sh. The docs do not describe an authenticated API for them. The ci-templates page says \"Zero API keys required for single-target checks\". It does not document key-based access for anything else.'\n"
source_yaml_url: https://artifacts.apis.io/getdmarcpulse-com/authentication/getdmarcpulse-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- DMARC
- SPF
- DKIM
- BIMI
- Email Security
- DNS
- Email Authentication
---
