---
anonymous_access: false
api_key_in: []
api_specs:
- filename: slidedrift-com-discovery-api-openapi.yml
  format: yaml
  label: SlideDrift Discovery API
  slug: slidedrift-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slidedrift-com/openapi/slidedrift-com-discovery-api-openapi.yml
- filename: slidedrift-com-mcp-api-openapi.yml
  format: yaml
  label: SlideDrift MCP API
  slug: slidedrift-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slidedrift-com/openapi/slidedrift-com-mcp-api-openapi.yml
- filename: slidedrift-com-openapi-json-api-openapi.yml
  format: yaml
  label: SlideDrift Openapi.json API
  slug: slidedrift-com-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slidedrift-com/openapi/slidedrift-com-openapi-json-api-openapi.yml
- filename: slidedrift-com-slidedrift-agent-api-api-openapi.yml
  format: yaml
  label: SlideDrift SlideDrift Agent API
  slug: slidedrift-com-slidedrift-agent-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slidedrift-com/openapi/slidedrift-com-slidedrift-agent-api-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: SlideDrift Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: SlideDrift secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: SlideDrift
provider_slug: slidedrift-com
scheme_count: 1
schemes:
- description: OAuth 2.1 authorization-code flow with PKCE. Supabase handles identity authorization. SlideDrift's access-token hook adds signed application permissions, and the MCP server validates issuer, audience, expiry, enabled connection state, ownership, and those permissions on every request.
  flows:
  - authorizationUrl: https://slidedrift.com/api/auth/oauth2/authorize
    flow: authorizationCode
    scopes: 0
    tokenUrl: https://slidedrift.com/api/auth/oauth2/token
  name: slideDriftOAuth
  sources:
  - openapi/slidedrift-com-openapi.json
  type: oauth2
slug: slidedrift-com-authentication
source_filename: slidedrift-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/slidedrift-com-openapi.json\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: slideDriftOAuth\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://slidedrift.com/api/auth/oauth2/authorize\n    tokenUrl: https://slidedrift.com/api/auth/oauth2/token\n    scopes: 0\n  description: OAuth 2.1 authorization-code flow with PKCE. Supabase handles identity authorization.\n    SlideDrift's access-token hook adds signed application permissions, and the MCP server validates\n    issuer, audience, expiry, enabled connection state, ownership, and those permissions on\n    every request.\n  sources:\n  - openapi/slidedrift-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/slidedrift-com/authentication/slidedrift-com-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Company
- Software-as-a-Service
- LinkedIn
- Content Creation
- Automation
---
