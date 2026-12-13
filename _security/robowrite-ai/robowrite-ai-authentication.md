---
anonymous_access: false
api_key_in: []
api_specs:
- filename: robowrite-ai-public-api-api-openapi.yml
  format: yaml
  label: RoboWrite Public API
  slug: robowrite-ai-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/robowrite-ai/openapi/robowrite-ai-public-api-api-openapi.yml
auth_types: []
description: RoboWrite MCP uses OAuth authentication via browser sign‑in. The client ID is a public application identifier; no client secret is required.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: RoboWrite Authentication
name_suffix: Authentication
oauth_flows: []
overview: RoboWrite declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: RoboWrite
provider_slug: robowrite-ai
scheme_count: 1
schemes:
- evidence: The client ID is a public application identifier; no client secret is required.
  flows:
  - authorization_code
  how_to_obtain: Obtain a client ID via Client ID Metadata Documents (CIMD) during the browser sign‑in and workspace consent steps.
  name: OAuth2
  scopes:
  - robowrite:organizations:read
  - robowrite:content:all_orgs
  - offline_access
  type: oauth2
slug: robowrite-ai-authentication
source_filename: robowrite-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://www.robowrite.ai/guides/robowrite-mcp
source_yaml: "generated: '2026-11-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.robowrite.ai/guides/robowrite-mcp\nsources:\n- https://www.robowrite.ai/guides/robowrite-mcp\ndescription: RoboWrite MCP uses OAuth authentication via browser sign‑in. The client ID is a public application identifier; no client secret is\n  required.\nschemes:\n- type: oauth2\n  name: OAuth2\n  evidence: The client ID is a public application identifier; no client secret is required.\n  flows:\n  - authorization_code\n  scopes:\n  - robowrite:organizations:read\n  - robowrite:content:all_orgs\n  - offline_access\n  how_to_obtain: Obtain a client ID via Client ID Metadata Documents (CIMD) during the browser sign‑in and workspace consent steps.\ndocs: https://www.robowrite.ai/guides/robowrite-mcp\n"
source_yaml_url: https://artifacts.apis.io/robowrite-ai/authentication/robowrite-ai-authentication.yml
summary_line: 1 scheme
tags:
- SEO
- Content Planning
- AI Writing
- Software-as-a-Service
- Keyword Research
- Content Generation
- CMS Integration
---
