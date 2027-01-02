---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: versium-account-base-list-abm-api-openapi.yml
  format: yaml
  label: Account Based List (ABM) API
  slug: account-based-list-abm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/versium/openapi/versium-account-base-list-abm-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Versium Authentication
name_suffix: Authentication
oauth_flows: []
overview: Versium secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Versium
provider_slug: versium
scheme_count: 1
schemes:
- in: header
  name: sec0
  parameter: x-versium-api-key
  sources:
  - openapi/versium-account-base-list-abm-api-openapi.yml
  - openapi/versium-b2b2c-crosswalk-append-api-openapi.yml
  - openapi/versium-consumer-to-business-record-append-api-openapi.yml
  - openapi/versium-contact-append-api-openapi.yml
  - openapi/versium-demographic-append-api-openapi.yml
  - openapi/versium-firmographic-append-api-openapi.yml
  - openapi/versium-hem-to-business-domain-hem2bizdomain-api-openapi.yml
  - openapi/versium-ip-to-domain-ip2domain-api-openapi.yml
  - openapi/versium-online-audience-append-api-openapi.yml
  - openapi/versium-predictive-scores-api-openapi.yml
  - openapi/versium-suppression-lists-api-openapi.yml
  type: apiKey
slug: versium-authentication
source_filename: versium-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://api-documentation.versium.com/reference/authentication\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: sec0\n  type: apiKey\n  in: header\n  parameter: x-versium-api-key\n  sources:\n  - openapi/versium-account-base-list-abm-api-openapi.yml\n  - openapi/versium-b2b2c-crosswalk-append-api-openapi.yml\n  - openapi/versium-consumer-to-business-record-append-api-openapi.yml\n  - openapi/versium-contact-append-api-openapi.yml\n  - openapi/versium-demographic-append-api-openapi.yml\n  - openapi/versium-firmographic-append-api-openapi.yml\n  - openapi/versium-hem-to-business-domain-hem2bizdomain-api-openapi.yml\n  - openapi/versium-ip-to-domain-ip2domain-api-openapi.yml\n  - openapi/versium-online-audience-append-api-openapi.yml\n  - openapi/versium-predictive-scores-api-openapi.yml\n  - openapi/versium-suppression-lists-api-openapi.yml\ndocs: https://api-documentation.versium.com/reference/authentication\n\
  notes:\n- Authentication is done by passing the API key in the \"x-versium-api-Key\" header;\n  keys are case-sensitive and all requests must use HTTPS.\n- 'Keys are created and deleted in the REACH web app (Settings > Manage API Keys):\n  https://api-documentation.versium.com/docs/create-and-delete-api-keys'\n- 'Optional per-key IPv4/CIDR allowlist; IPv6 is rejected when an allowlist is set:\n  https://api-documentation.versium.com/docs/restrict-api-keys-by-ip'\n"
source_yaml_url: https://artifacts.apis.io/versium/authentication/versium-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Data Enrichment
- Identity Resolution
- Marketing Data
- B2B Data
- Consumer Data
- Audience Targeting
- MCP
---
