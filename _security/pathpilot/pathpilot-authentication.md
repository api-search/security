---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pathpilot-openapi-generated.yml
  format: yaml
  label: PathPilot Collections API
  slug: pathpilot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pathpilot/openapi/_ae-authored/pathpilot-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: PathPilot Authentication
name_suffix: Authentication
oauth_flows: []
overview: PathPilot declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: PathPilot
provider_slug: pathpilot
scheme_count: 1
schemes:
- in: null
  issuance: API keys are issued after you request access at getpathpilot.com.
  location_note: not stated publicly; the full reference is provided after access is granted
  name: organization-api-key
  quote: Every developer endpoint is authenticated with an organization API key passed on the request. Requests are scoped to the calling organization, so you only ever see and modify your own campaigns, attempts, and results.
  scope: organization
  type: apiKey
slug: pathpilot-authentication
source_filename: pathpilot-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.getpathpilot.com/products/collections-api.md\ndocs: https://docs.getpathpilot.com/products/collections-api\nsummary: Every Collections developer endpoint under /api/v1/developer/* is authenticated with an organization-scoped API key passed on the request; keys are issued after an access request at getpathpilot.com. The public page does not state the header or parameter name.\nschemes:\n- name: organization-api-key\n  type: apiKey\n  in: null\n  location_note: not stated publicly; the full reference is provided after access is granted\n  scope: organization\n  quote: Every developer endpoint is authenticated with an organization API key passed on the request. Requests are scoped to the calling organization, so you only ever see and modify your own campaigns, attempts, and results.\n  issuance: API keys are issued after you request access at getpathpilot.com.\n"
source_yaml_url: https://artifacts.apis.io/pathpilot/authentication/pathpilot-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- AI Agents
- Collection
- Lending
- Fintech
- Voice AI
- WhatsApp
- Quality Assurance
---
