---
anonymous_access: false
api_key_in: []
api_specs:
- filename: b12-labs-capabilities-api-openapi.yml
  format: yaml
  label: b12 Labs Capabilities API
  slug: b12-labs-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/b12-labs/openapi/b12-labs-capabilities-api-openapi.yml
- filename: b12-labs-credits-api-openapi.yml
  format: yaml
  label: b12 Labs Credits API
  slug: b12-labs-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/b12-labs/openapi/b12-labs-credits-api-openapi.yml
- filename: b12-labs-health-api-openapi.yml
  format: yaml
  label: b12 Labs Health API
  slug: b12-labs-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/b12-labs/openapi/b12-labs-health-api-openapi.yml
- filename: b12-labs-ready-api-openapi.yml
  format: yaml
  label: b12 Labs Ready API
  slug: b12-labs-ready-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/b12-labs/openapi/b12-labs-ready-api-openapi.yml
- filename: b12-labs-route-searches-api-openapi.yml
  format: yaml
  label: b12 Labs Route Searches API
  slug: b12-labs-route-searches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/b12-labs/openapi/b12-labs-route-searches-api-openapi.yml
- filename: b12-labs-synthesis-campaigns-api-openapi.yml
  format: yaml
  label: b12 Labs Synthesis Campaigns API
  slug: b12-labs-synthesis-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/b12-labs/openapi/b12-labs-synthesis-campaigns-api-openapi.yml
- filename: b12-labs-usage-api-openapi.yml
  format: yaml
  label: b12 Labs Usage API
  slug: b12-labs-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/b12-labs/openapi/b12-labs-usage-api-openapi.yml
auth_types: []
description: Authentication methods for the Cobalt MCP endpoint
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: b12 Labs Authentication
name_suffix: Authentication
oauth_flows: []
overview: b12 Labs declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: b12 Labs
provider_slug: b12-labs
scheme_count: 2
schemes:
- evidence: Configure your HTTP MCP client to send the key as a Bearer token in the `Authorization` header.
  header: Authorization
  how_to_obtain: Store the key in your secret manager and make its value available to your client process as `COBALT_API_KEY`.
  location: header
  name: Cobalt API key
  type: http-bearer
- evidence: Sign in with your b12 account ...
  flows:
  - authorization_code
  header: Authorization
  how_to_obtain: User signs in via browser; the provider issues an OAuth access token.
  location: header
  name: Browser sign‑in (OAuth)
  scopes:
  - cobalt:runlog:read
  - cobalt:replay:run
  type: oauth2
slug: b12-labs-authentication
source_filename: b12-labs-authentication.yml
source_heading: Authentication Profile
source_url: https://b12-labs.com/docs/cobalt-mcp/COBALT_MCP_GUIDE.md
source_yaml: "generated: '2026-12-10'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://b12-labs.com/docs/cobalt-mcp/COBALT_MCP_GUIDE.md\nsources:\n- https://b12-labs.com/docs/cobalt-mcp/COBALT_MCP_GUIDE.md\n- https://b12-labs.com/docs/cobalt-mcp/cobalt-mcp-tools.json\n- https://b12-labs.com/docs/selenium-route-search/MCP_REFERENCE.md\n- https://b12-labs.com/docs/selenium-route-search/selenium-mcp-viewer-host.zip\ndescription: Authentication methods for the Cobalt MCP endpoint\nschemes:\n- type: http-bearer\n  name: Cobalt API key\n  evidence: Configure your HTTP MCP client to send the key as a Bearer token in the `Authorization` header.\n  location: header\n  header: Authorization\n  how_to_obtain: Store the key in your secret manager and make its value available to your client process as `COBALT_API_KEY`.\n- type: oauth2\n  name: Browser sign‑in (OAuth)\n  evidence: Sign in with your b12 account ...\n  location: header\n  header: Authorization\n  flows:\n\
  \  - authorization_code\n  scopes:\n  - cobalt:runlog:read\n  - cobalt:replay:run\n  how_to_obtain: User signs in via browser; the provider issues an OAuth access token.\ndocs: https://b12-labs.com/docs/cobalt-mcp/COBALT_MCP_GUIDE.md\n"
source_yaml_url: https://artifacts.apis.io/b12-labs/authentication/b12-labs-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Chemistry
- Lab Automation
- Drug Discovery
---
