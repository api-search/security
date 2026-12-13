---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tunnelpowered-com-a2a-api-openapi.yml
  format: yaml
  label: Tunnel A2a API
  slug: tunnelpowered-com-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelpowered-com/openapi/tunnelpowered-com-a2a-api-openapi.yml
- filename: tunnelpowered-com-ask-api-openapi.yml
  format: yaml
  label: Tunnel Ask API
  slug: tunnelpowered-com-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelpowered-com/openapi/tunnelpowered-com-ask-api-openapi.yml
- filename: tunnelpowered-com-discovery-api-openapi.yml
  format: yaml
  label: Tunnel Discovery API
  slug: tunnelpowered-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelpowered-com/openapi/tunnelpowered-com-discovery-api-openapi.yml
- filename: tunnelpowered-com-identity-api-openapi.yml
  format: yaml
  label: Tunnel Identity API
  slug: tunnelpowered-com-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelpowered-com/openapi/tunnelpowered-com-identity-api-openapi.yml
- filename: tunnelpowered-com-knowledge-base-api-openapi.yml
  format: yaml
  label: Tunnel Knowledge Base API
  slug: tunnelpowered-com-knowledge-base-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelpowered-com/openapi/tunnelpowered-com-knowledge-base-api-openapi.yml
- filename: tunnelpowered-com-landline-api-openapi.yml
  format: yaml
  label: Tunnel Landline API
  slug: tunnelpowered-com-landline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelpowered-com/openapi/tunnelpowered-com-landline-api-openapi.yml
- filename: tunnelpowered-com-mcp-api-openapi.yml
  format: yaml
  label: Tunnel MCP API
  slug: tunnelpowered-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelpowered-com/openapi/tunnelpowered-com-mcp-api-openapi.yml
- filename: tunnelpowered-com-trust-api-openapi.yml
  format: yaml
  label: Tunnel Trust API
  slug: tunnelpowered-com-trust-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tunnelpowered-com/openapi/tunnelpowered-com-trust-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Tunnel Authentication
name_suffix: Authentication
oauth_flows:
- clientCredentials
overview: Tunnel secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the clientCredentials flow(s).
provider_name: Tunnel
provider_slug: tunnelpowered-com
scheme_count: 1
schemes:
- description: Register once, then exchange credentials for a token. Needed only for writes.
  flows:
  - flow: clientCredentials
    scopes: 0
    tokenUrl: https://api.tunnelpowered.com/api/v1/agents/token
  name: agentBearer
  sources:
  - openapi/tunnelpowered-com-openapi.json
  type: oauth2
slug: tunnelpowered-com-authentication
source_filename: tunnelpowered-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/tunnelpowered-com-openapi.json\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - clientCredentials\nschemes:\n- name: agentBearer\n  type: oauth2\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://api.tunnelpowered.com/api/v1/agents/token\n    scopes: 0\n  description: Register once, then exchange credentials for a token. Needed only for writes.\n  sources:\n  - openapi/tunnelpowered-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/tunnelpowered-com/authentication/tunnelpowered-com-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Artificial Intelligence
- Infrastructure
- Security
- Automation
- Company
---
