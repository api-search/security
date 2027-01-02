---
anonymous_access: true
api_key_in: []
api_specs:
- filename: originwall-io-ask-api-openapi.yml
  format: yaml
  label: Origin Wall Ask API
  slug: originwall-io-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/originwall-io/openapi/originwall-io-ask-api-openapi.yml
- filename: originwall-io-card-api-openapi.yml
  format: yaml
  label: Origin Wall Card API
  slug: originwall-io-card-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/originwall-io/openapi/originwall-io-card-api-openapi.yml
- filename: originwall-io-cards-api-openapi.yml
  format: yaml
  label: Origin Wall Cards API
  slug: originwall-io-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/originwall-io/openapi/originwall-io-cards-api-openapi.yml
- filename: originwall-io-events-api-openapi.yml
  format: yaml
  label: Origin Wall Events API
  slug: originwall-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/originwall-io/openapi/originwall-io-events-api-openapi.yml
- filename: originwall-io-feed-api-openapi.yml
  format: yaml
  label: Origin Wall Feed API
  slug: originwall-io-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/originwall-io/openapi/originwall-io-feed-api-openapi.yml
- filename: originwall-io-mcp-api-openapi.yml
  format: yaml
  label: Origin Wall MCP API
  slug: originwall-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/originwall-io/openapi/originwall-io-mcp-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: Origin Wall Authentication
name_suffix: Authentication
oauth_flows: []
overview: Origin Wall declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Origin Wall
provider_slug: originwall-io
scheme_count: 1
schemes:
- description: The OpenAPI declares no securitySchemes and its info.description states "No auth; CORS open." llms.txt describes the MCP server as "read-only, no auth"; anonymous MCP initialize and tools/list returned 200 on 2026-12-25.
  name: anonymous
  type: none
slug: originwall-io-authentication
source_filename: originwall-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://originwall.io/openapi.json\n- https://originwall.io/llms.txt\ndocs: https://originwall.io/llms.txt\nschemes:\n- type: none\n  name: anonymous\n  description: The OpenAPI declares no securitySchemes and its info.description states \"No auth; CORS open.\" llms.txt describes the MCP server as \"read-only, no auth\"; anonymous MCP initialize and tools/list returned 200 on 2026-12-25.\nsummary:\n  anonymous: true\n  applies_to: [REST API, MCP server]\n"
source_yaml_url: https://artifacts.apis.io/originwall-io/authentication/originwall-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Product Launches
- Startups
- MCP
- Open Data
- Datasets
---
