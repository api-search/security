---
anonymous_access: false
api_key_in: []
api_specs:
- filename: opencrawl-ask-api-openapi.yml
  format: yaml
  label: OpenCrawl Ask API
  slug: opencrawl-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencrawl/openapi/opencrawl-ask-api-openapi.yml
- filename: opencrawl-mcp-api-openapi.yml
  format: yaml
  label: OpenCrawl MCP API
  slug: opencrawl-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencrawl/openapi/opencrawl-mcp-api-openapi.yml
auth_types: []
description: OpenCrawl authentication uses a workspace‑owned API key presented as a bearer token.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: OpenCrawl Authentication
name_suffix: Authentication
oauth_flows: []
overview: OpenCrawl declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: OpenCrawl
provider_slug: opencrawl
scheme_count: 1
schemes:
- evidence: Copy the key into the service’s secret store as OPENCRAWL_TOKEN and expose it to the service process.
  header: Authorization
  how_to_obtain: Create an API key in the workspace Settings → API keys page, then copy the key (shown only once) into your service’s secret store as OPENCRAWL_TOKEN.
  location: header
  name: Bearer
  type: http-bearer
slug: opencrawl-authentication
source_filename: opencrawl-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.getopencrawl.com/workspace/api-keys/
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.getopencrawl.com/workspace/api-keys/\nsources:\n- https://docs.getopencrawl.com/workspace/api-keys/\n- https://docs.getopencrawl.com/index.md\n- https://docs.getopencrawl.com/\ndescription: OpenCrawl authentication uses a workspace‑owned API key presented as a bearer token.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Copy the key into the service’s secret store as OPENCRAWL_TOKEN and expose it to the service process.\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in the workspace Settings → API keys page, then copy the key (shown only once) into your service’s secret store\n    as OPENCRAWL_TOKEN.\ndocs: https://docs.getopencrawl.com/workspace/api-keys/\n"
source_yaml_url: https://artifacts.apis.io/opencrawl/authentication/opencrawl-authentication.yml
summary_line: 1 scheme
tags:
- Company
- AI Agents
- Coding Agents
- MCP
- Agent Memory
- Developer Tools
- Search
- Open Source
- Self-Hosted
- Collaboration
---
