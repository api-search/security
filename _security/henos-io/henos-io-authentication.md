---
anonymous_access: true
api_key_in: []
api_specs:
- filename: henos-io-actions-api-openapi.yml
  format: yaml
  label: henosis Actions API
  slug: henos-io-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/henos-io/openapi/henos-io-actions-api-openapi.yml
- filename: henos-io-connections-api-openapi.yml
  format: yaml
  label: henosis Connections API
  slug: henos-io-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/henos-io/openapi/henos-io-connections-api-openapi.yml
- filename: henos-io-documents-api-openapi.yml
  format: yaml
  label: henosis Documents API
  slug: henos-io-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/henos-io/openapi/henos-io-documents-api-openapi.yml
- filename: henos-io-entities-api-openapi.yml
  format: yaml
  label: henosis Entities API
  slug: henos-io-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/henos-io/openapi/henos-io-entities-api-openapi.yml
- filename: henos-io-explorer-api-openapi.yml
  format: yaml
  label: henosis Explorer API
  slug: henos-io-explorer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/henos-io/openapi/henos-io-explorer-api-openapi.yml
- filename: henos-io-graph-api-openapi.yml
  format: yaml
  label: henosis Graph API
  slug: henos-io-graph-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/henos-io/openapi/henos-io-graph-api-openapi.yml
- filename: henos-io-health-api-openapi.yml
  format: yaml
  label: henosis Health API
  slug: henos-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/henos-io/openapi/henos-io-health-api-openapi.yml
- filename: henos-io-observations-api-openapi.yml
  format: yaml
  label: henosis Observations API
  slug: henos-io-observations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/henos-io/openapi/henos-io-observations-api-openapi.yml
- filename: henos-io-ontology-api-openapi.yml
  format: yaml
  label: henosis Ontology API
  slug: henos-io-ontology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/henos-io/openapi/henos-io-ontology-api-openapi.yml
- filename: henos-io-project-api-openapi.yml
  format: yaml
  label: henosis Project API
  slug: henos-io-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/henos-io/openapi/henos-io-project-api-openapi.yml
- filename: henos-io-relationships-api-openapi.yml
  format: yaml
  label: henosis Relationships API
  slug: henos-io-relationships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/henos-io/openapi/henos-io-relationships-api-openapi.yml
- filename: henos-io-search-api-openapi.yml
  format: yaml
  label: henosis Search API
  slug: henos-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/henos-io/openapi/henos-io-search-api-openapi.yml
- filename: henos-io-select-api-openapi.yml
  format: yaml
  label: henosis Select API
  slug: henos-io-select-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/henos-io/openapi/henos-io-select-api-openapi.yml
- filename: henos-io-stream-api-openapi.yml
  format: yaml
  label: henosis Stream API
  slug: henos-io-stream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/henos-io/openapi/henos-io-stream-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: henosis Authentication
name_suffix: Authentication
oauth_flows: []
overview: henosis declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: henosis
provider_slug: henos-io
scheme_count: 1
schemes:
- applies_to:
  - REST /v1
  - MCP /mcp
  description: '"The engine ships no authentication or authorization. There are no API keys, no user accounts, and no per-entity access control. Every REST endpoint and MCP tool is available to anything that can reach the server." Deployments beyond localhost must place authentication and TLS in front (reverse proxy or identity-aware gateway). The OpenAPI declares no securitySchemes.'
  type: none
slug: henos-io-authentication
source_filename: henos-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: henosis authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://github.com/henos-io/henosis/blob/main/SECURITY.md\ndocs: https://github.com/henos-io/henosis#security\nschemes:\n- type: none\n  description: '\"The engine ships no authentication or authorization. There are no API keys, no user accounts, and no per-entity access control. Every REST endpoint and MCP tool is available to anything that can reach the server.\" Deployments beyond localhost must place authentication and TLS in front (reverse proxy or identity-aware gateway). The OpenAPI declares no securitySchemes.'\n  applies_to: [REST /v1, MCP /mcp]\nhosted_demos:\n  auth: none\n  note: oil-gas, electricity and aviation .try.henos.io are read-only and need no sign-up (https://www.henos.io/try).\n"
source_yaml_url: https://artifacts.apis.io/henos-io/authentication/henos-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Asset Management
- Digital Twin
- Knowledge Graph
- Ontology
- MCP
- Open Source
- Industrial Data
- Python
---
