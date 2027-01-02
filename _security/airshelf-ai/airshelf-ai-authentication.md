---
anonymous_access: true
api_key_in: []
api_specs:
- filename: airshelf-ai-catalog-api-openapi.yml
  format: yaml
  label: AirShelf Catalog API
  slug: airshelf-ai-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airshelf-ai/openapi/airshelf-ai-catalog-api-openapi.yml
- filename: airshelf-ai-shop-api-openapi.yml
  format: yaml
  label: AirShelf Shop API
  slug: airshelf-ai-shop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airshelf-ai/openapi/airshelf-ai-shop-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: AirShelf Authentication
name_suffix: Authentication
oauth_flows: []
overview: AirShelf declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: AirShelf
provider_slug: airshelf-ai
scheme_count: 3
schemes:
- applies_to:
  - AirShelf Catalog API
  - AirShelf Shop API
  - AirShelf Catalog MCP Server
  evidence: '"Public search accepts requests without an API key. Rate limits apply." (airshelf.com/api); "no install, no API key" (mcp.airshelf.ai/llms.txt). Neither OpenAPI declares securitySchemes.'
  name: none
  type: none
- applies_to:
  - toolbox
  env_vars:
  - TOOLBOX_TOKEN
  evidence: '"MCP endpoint: https://door.tools.airshelf.ai/mcp, over HTTP, with the header Authorization: Bearer <token>." One token per verified email.'
  header: Authorization
  in: header
  name: toolbox bearer token
  obtain: https://tools.airshelf.ai/start
  scheme: bearer
  type: http
- applies_to:
  - https://dashboard.airshelf.ai/api/mcp
  authorization_servers:
  - https://clerk.airshelf.ai
  bearer_methods_supported:
  - header
  evidence: https://dashboard.airshelf.ai/.well-known/oauth-protected-resource (200)
  name: dashboard OAuth
  type: oauth2
slug: airshelf-ai-authentication
source_filename: airshelf-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://airshelf.com/api\n- https://mcp.airshelf.ai/llms.txt\n- https://tools.airshelf.ai/llms.txt\n- https://dashboard.airshelf.ai/.well-known/oauth-protected-resource\ndocs: https://airshelf.com/api\nsummary: The catalog REST API, Shop API and catalog MCP server are public and need no key; toolbox needs a bearer token; the dashboard MCP is OAuth-protected via Clerk.\nschemes:\n- name: none\n  type: none\n  applies_to:\n  - AirShelf Catalog API\n  - AirShelf Shop API\n  - AirShelf Catalog MCP Server\n  evidence: '\"Public search accepts requests without an API key. Rate limits apply.\" (airshelf.com/api); \"no install, no API key\" (mcp.airshelf.ai/llms.txt). Neither OpenAPI declares securitySchemes.'\n- name: toolbox bearer token\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  applies_to:\n  - toolbox\n  env_vars:\n  - TOOLBOX_TOKEN\n  obtain: https://tools.airshelf.ai/start\n  evidence: '\"MCP\
  \ endpoint: https://door.tools.airshelf.ai/mcp, over HTTP, with the header Authorization: Bearer <token>.\" One token per verified email.'\n- name: dashboard OAuth\n  type: oauth2\n  authorization_servers:\n  - https://clerk.airshelf.ai\n  bearer_methods_supported:\n  - header\n  applies_to:\n  - https://dashboard.airshelf.ai/api/mcp\n  evidence: https://dashboard.airshelf.ai/.well-known/oauth-protected-resource (200)\n"
source_yaml_url: https://artifacts.apis.io/airshelf-ai/authentication/airshelf-ai-authentication.yml
summary_line: 3 schemes
tags:
- Agentic Commerce
- Product Catalog
- MCP
- Product Data
- E-Commerce
- AI Agents
- Price Comparison
- B2B
---
