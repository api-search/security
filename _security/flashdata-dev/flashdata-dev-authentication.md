---
anonymous_access: false
api_key_in: []
api_specs:
- filename: flashdata-dev-data-queries-api-openapi.yml
  format: yaml
  label: FlashData Google Search and YouTube Data API
  slug: flashdata-dev-data-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flashdata-dev/openapi/flashdata-dev-data-queries-api-openapi.yml
- filename: flashdata-dev-agent-connections-api-openapi.yml
  format: yaml
  label: FlashData Agent Connections API
  slug: flashdata-dev-agent-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flashdata-dev/openapi/flashdata-dev-agent-connections-api-openapi.yml
- filename: flashdata-dev-api-keys-api-openapi.yml
  format: yaml
  label: FlashData API Keys API
  slug: flashdata-dev-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flashdata-dev/openapi/flashdata-dev-api-keys-api-openapi.yml
- filename: flashdata-dev-bulk-jobs-api-openapi.yml
  format: yaml
  label: FlashData Bulk Jobs API
  slug: flashdata-dev-bulk-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flashdata-dev/openapi/flashdata-dev-bulk-jobs-api-openapi.yml
- filename: flashdata-dev-catalog-api-openapi.yml
  format: yaml
  label: FlashData Catalog API
  slug: flashdata-dev-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flashdata-dev/openapi/flashdata-dev-catalog-api-openapi.yml
- filename: flashdata-dev-credits-api-openapi.yml
  format: yaml
  label: FlashData Credits API
  slug: flashdata-dev-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flashdata-dev/openapi/flashdata-dev-credits-api-openapi.yml
- filename: flashdata-dev-jobs-api-openapi.yml
  format: yaml
  label: FlashData Jobs API
  slug: flashdata-dev-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flashdata-dev/openapi/flashdata-dev-jobs-api-openapi.yml
- filename: flashdata-dev-system-api-openapi.yml
  format: yaml
  label: FlashData System API
  slug: flashdata-dev-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flashdata-dev/openapi/flashdata-dev-system-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: FlashData Authentication
name_suffix: Authentication
oauth_flows: []
overview: FlashData declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: FlashData
provider_slug: flashdata-dev
scheme_count: 2
schemes:
- evidence: REST requests use X-API-Key with a trial or owner key.
  header: X-API-Key
  location: header
  name: X-API-Key
  type: apiKey
- evidence: 'Authorization: Bearer YOUR_MCP_ACCESS_TOKEN'
  header: Authorization
  location: header
  name: Authorization
  type: http-bearer
slug: flashdata-dev-authentication
source_filename: flashdata-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://flashdata.dev/auth.md
source_yaml: "generated: '2026-12-13'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://flashdata.dev/auth.md\nsources:\n- https://flashdata.dev/auth.md\n- https://flashdata.dev/docs/guides/headers-and-authentication/reference.md\n- https://flashdata.dev/docs/guides/api-keys-and-permissions/reference.md\n- https://flashdata.dev/docs/guides/agent-access/reference.md\nschemes:\n- type: apiKey\n  name: X-API-Key\n  evidence: REST requests use X-API-Key with a trial or owner key.\n  location: header\n  header: X-API-Key\n- type: http-bearer\n  name: Authorization\n  evidence: 'Authorization: Bearer YOUR_MCP_ACCESS_TOKEN'\n  location: header\n  header: Authorization\ndocs: https://flashdata.dev/auth.md\n"
source_yaml_url: https://artifacts.apis.io/flashdata-dev/authentication/flashdata-dev-authentication.yml
summary_line: 2 schemes
tags:
- SERP
- Video Metadata
- Media Download
- Cloud Storage
- Developer Tools
- AI Agents
- Google Search
- YouTube
- Transcripts
- Captions
- MCP
- Agent Skills
---
