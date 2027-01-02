---
anonymous_access: true
api_key_in: []
api_specs:
- filename: agentsallowed-io-all-csv-api-openapi.yml
  format: yaml
  label: Agents Allowed All.csv API
  slug: agentsallowed-io-all-csv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsallowed-io/openapi/agentsallowed-io-all-csv-api-openapi.yml
- filename: agentsallowed-io-all-json-api-openapi.yml
  format: yaml
  label: Agents Allowed All.json API
  slug: agentsallowed-io-all-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsallowed-io/openapi/agentsallowed-io-all-json-api-openapi.yml
- filename: agentsallowed-io-changes-api-openapi.yml
  format: yaml
  label: Agents Allowed Changes API
  slug: agentsallowed-io-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsallowed-io/openapi/agentsallowed-io-changes-api-openapi.yml
- filename: agentsallowed-io-changes-json-api-openapi.yml
  format: yaml
  label: Agents Allowed Changes.json API
  slug: agentsallowed-io-changes-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsallowed-io/openapi/agentsallowed-io-changes-json-api-openapi.yml
- filename: agentsallowed-io-check-api-openapi.yml
  format: yaml
  label: Agents Allowed Check API
  slug: agentsallowed-io-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsallowed-io/openapi/agentsallowed-io-check-api-openapi.yml
- filename: agentsallowed-io-domains-api-openapi.yml
  format: yaml
  label: Agents Allowed Domains API
  slug: agentsallowed-io-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsallowed-io/openapi/agentsallowed-io-domains-api-openapi.yml
- filename: agentsallowed-io-index-json-api-openapi.yml
  format: yaml
  label: Agents Allowed Index.json API
  slug: agentsallowed-io-index-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsallowed-io/openapi/agentsallowed-io-index-json-api-openapi.yml
- filename: agentsallowed-io-reports-api-openapi.yml
  format: yaml
  label: Agents Allowed Reports API
  slug: agentsallowed-io-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsallowed-io/openapi/agentsallowed-io-reports-api-openapi.yml
- filename: agentsallowed-io-submissions-api-openapi.yml
  format: yaml
  label: Agents Allowed Submissions API
  slug: agentsallowed-io-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentsallowed-io/openapi/agentsallowed-io-submissions-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: Agents Allowed Authentication
name_suffix: Authentication
oauth_flows: []
overview: Agents Allowed declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Agents Allowed
provider_slug: agentsallowed-io
scheme_count: 1
schemes:
- applies_to:
  - REST /api/v1/*
  - MCP https://agentsallowed.io/mcp
  - A2A https://agentsallowed.io/a2a
  description: No authentication. The OpenAPI info.description says "No auth. CORS open." and the developers page says "no account or key". The MCP server needs no sign-in and the A2A endpoint is anonymous.
  type: none
slug: agentsallowed-io-authentication
source_filename: agentsallowed-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://agentsallowed.io/developers/\n- https://agentsallowed.io/api/v1/openapi.json\ndocs: https://agentsallowed.io/developers/\nschemes:\n- type: none\n  description: No authentication. The OpenAPI info.description says \"No auth. CORS open.\" and the developers page says \"no account or key\". The MCP server needs no sign-in and the A2A endpoint is anonymous.\n  applies_to: [REST /api/v1/*, MCP https://agentsallowed.io/mcp, A2A https://agentsallowed.io/a2a]\nsummary:\n  anonymous: true\n  rate_limited_by: IP address (60 requests per minute per IP)\n"
source_yaml_url: https://artifacts.apis.io/agentsallowed-io/authentication/agentsallowed-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- AI Agents
- Agent Access
- Directory
- MCP
- A2A
- Agentic Commerce
- Open Data
---
