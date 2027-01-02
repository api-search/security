---
anonymous_access: false
api_key_in: []
api_specs:
- filename: opute-io-health-api-openapi.yml
  format: yaml
  label: Opute Host Agent Health API
  slug: opute-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opute-io/openapi/opute-io-health-api-openapi.yml
- filename: opute-io-mcp-api-openapi.yml
  format: yaml
  label: Opute Host Agent MCP API
  slug: opute-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opute-io/openapi/opute-io-mcp-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Opute Host Agent Authentication
name_suffix: Authentication
oauth_flows: []
overview: Opute Host Agent secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Opute Host Agent
provider_slug: opute-io
scheme_count: 2
schemes:
- description: Bootstrap MCP_AUTH_TOKEN
  name: bearerAuth
  notes: Operator generates the token (openssl rand -hex 32) and sets MCP_AUTH_TOKEN; /mcp returns 401 without it; GET /health is intentionally open. The bootstrap bearer mutates only when the agent is started with --allow-mutations.
  scheme: bearer
  sources:
  - openapi/opute-io-openapi.yml
  - https://opute.io/docs/configuration
  type: http
- description: Machine OAuth clients declared in OPUTE_OAUTH_CLIENTS with grants id or id:read (read only) or id:mutate; a token with the mutate scope admits non-read tools.
  name: oauth-machine-clients
  note: Documented in prose only; the OpenAPI declares no oauth2 securityScheme and no token endpoint is documented for the public Host Agent.
  scopes:
  - read
  - mutate
  sources:
  - https://opute.io/docs/configuration
  - https://opute.io/docs/resources
  type: oauth2
slug: opute-io-authentication
source_filename: opute-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://opute.io/docs/configuration\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: Bootstrap MCP_AUTH_TOKEN\n  sources:\n  - openapi/opute-io-openapi.yml\n  - https://opute.io/docs/configuration\n  notes: Operator generates the token (openssl rand -hex 32) and sets MCP_AUTH_TOKEN; /mcp returns 401 without it; GET /health is intentionally open. The bootstrap bearer mutates only when the agent is\n    started with --allow-mutations.\n- name: oauth-machine-clients\n  type: oauth2\n  description: Machine OAuth clients declared in OPUTE_OAUTH_CLIENTS with grants id or id:read (read only) or id:mutate; a token with the mutate scope admits non-read tools.\n  sources:\n  - https://opute.io/docs/configuration\n  - https://opute.io/docs/resources\n  scopes:\n  - read\n  - mutate\n  note: Documented in prose only; the OpenAPI declares no oauth2 securityScheme and\
  \ no token endpoint is documented for the public Host Agent.\ndocs: https://opute.io/docs/configuration\ndocs_also:\n- https://opute.io/docs/troubleshooting\n"
source_yaml_url: https://artifacts.apis.io/opute-io/authentication/opute-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- MCP
- Infrastructure
- Kubernetes
- Virtual Machines
- DevOps
- Open Source
- AI Agents
---
