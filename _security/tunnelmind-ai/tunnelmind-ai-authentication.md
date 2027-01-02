---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tunnelmind-ai-data-api-openapi.yml
  format: yaml
  label: TunnelMind Data API
  slug: tunnelmind-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelmind-ai/openapi/tunnelmind-ai-data-api-openapi.yml
- filename: tunnelmind-ai-agents-api-openapi.yml
  format: yaml
  label: TunnelMind Agents API
  slug: tunnelmind-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelmind-ai/openapi/tunnelmind-ai-agents-api-openapi.yml
- filename: tunnelmind-ai-audit-api-openapi.yml
  format: yaml
  label: TunnelMind Audit API
  slug: tunnelmind-ai-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelmind-ai/openapi/tunnelmind-ai-audit-api-openapi.yml
- filename: tunnelmind-ai-bgp-api-openapi.yml
  format: yaml
  label: TunnelMind BGP API
  slug: tunnelmind-ai-bgp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelmind-ai/openapi/tunnelmind-ai-bgp-api-openapi.yml
- filename: tunnelmind-ai-compliance-api-openapi.yml
  format: yaml
  label: TunnelMind Compliance API
  slug: tunnelmind-ai-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelmind-ai/openapi/tunnelmind-ai-compliance-api-openapi.yml
- filename: tunnelmind-ai-cross-lens-api-openapi.yml
  format: yaml
  label: TunnelMind Cross Lens API
  slug: tunnelmind-ai-cross-lens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelmind-ai/openapi/tunnelmind-ai-cross-lens-api-openapi.yml
- filename: tunnelmind-ai-domain-intelligence-api-openapi.yml
  format: yaml
  label: TunnelMind Domain Intelligence API
  slug: tunnelmind-ai-domain-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelmind-ai/openapi/tunnelmind-ai-domain-intelligence-api-openapi.yml
- filename: tunnelmind-ai-ghostroute-api-openapi.yml
  format: yaml
  label: TunnelMind Ghost Route API
  slug: tunnelmind-ai-ghostroute-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelmind-ai/openapi/tunnelmind-ai-ghostroute-api-openapi.yml
- filename: tunnelmind-ai-key-management-api-openapi.yml
  format: yaml
  label: TunnelMind Key Management API
  slug: tunnelmind-ai-key-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelmind-ai/openapi/tunnelmind-ai-key-management-api-openapi.yml
- filename: tunnelmind-ai-keys-api-openapi.yml
  format: yaml
  label: TunnelMind Keys API
  slug: tunnelmind-ai-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelmind-ai/openapi/tunnelmind-ai-keys-api-openapi.yml
- filename: tunnelmind-ai-meta-api-openapi.yml
  format: yaml
  label: TunnelMind Meta API
  slug: tunnelmind-ai-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelmind-ai/openapi/tunnelmind-ai-meta-api-openapi.yml
- filename: tunnelmind-ai-receipts-api-openapi.yml
  format: yaml
  label: TunnelMind Receipts API
  slug: tunnelmind-ai-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelmind-ai/openapi/tunnelmind-ai-receipts-api-openapi.yml
- filename: tunnelmind-ai-sigil-api-openapi.yml
  format: yaml
  label: TunnelMind Sigil API
  slug: tunnelmind-ai-sigil-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelmind-ai/openapi/tunnelmind-ai-sigil-api-openapi.yml
- filename: tunnelmind-ai-status-api-openapi.yml
  format: yaml
  label: TunnelMind Status API
  slug: tunnelmind-ai-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelmind-ai/openapi/tunnelmind-ai-status-api-openapi.yml
- filename: tunnelmind-ai-tasks-api-openapi.yml
  format: yaml
  label: TunnelMind Tasks API
  slug: tunnelmind-ai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelmind-ai/openapi/tunnelmind-ai-tasks-api-openapi.yml
- filename: tunnelmind-ai-tracker-data-api-openapi.yml
  format: yaml
  label: TunnelMind Tracker Data API
  slug: tunnelmind-ai-tracker-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelmind-ai/openapi/tunnelmind-ai-tracker-data-api-openapi.yml
- filename: tunnelmind-ai-verification-api-openapi.yml
  format: yaml
  label: TunnelMind Verification API
  slug: tunnelmind-ai-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelmind-ai/openapi/tunnelmind-ai-verification-api-openapi.yml
- filename: tunnelmind-ai-verify-api-openapi.yml
  format: yaml
  label: TunnelMind Verify API
  slug: tunnelmind-ai-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelmind-ai/openapi/tunnelmind-ai-verify-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: TunnelMind Authentication
name_suffix: Authentication
oauth_flows: []
overview: TunnelMind secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: TunnelMind
provider_slug: tunnelmind-ai
scheme_count: 1
schemes:
- description: 'Shared bearer token (the Worker''s CHANGES_TOKEN secret) held only by

    TunnelMind''s own agents. Gates POST /v1/changes.'
  name: ChangesToken
  scheme: bearer
  sources:
  - openapi/tunnelmind-ai-data-api-openapi.yml
  type: http
slug: tunnelmind-ai-authentication
source_filename: tunnelmind-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/tunnelmind-ai-data-api-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: ChangesToken\n  type: http\n  scheme: bearer\n  description: |-\n    Shared bearer token (the Worker's CHANGES_TOKEN secret) held only by\n    TunnelMind's own agents. Gates POST /v1/changes.\n  sources:\n  - openapi/tunnelmind-ai-data-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/tunnelmind-ai/authentication/tunnelmind-ai-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Threat Intelligence
- AdTech
- Privacy
- MCP
- x402
- Agent Trust
- Data API
---
