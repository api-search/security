---
anonymous_access: false
api_key_in: []
api_specs:
- filename: extraordinaire-ai-files-api-openapi.yml
  format: yaml
  label: Extraordinaire Files API
  slug: extraordinaire-ai-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extraordinaire-ai/openapi/extraordinaire-ai-files-api-openapi.yml
- filename: extraordinaire-ai-requests-api-openapi.yml
  format: yaml
  label: Extraordinaire Requests API
  slug: extraordinaire-ai-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extraordinaire-ai/openapi/extraordinaire-ai-requests-api-openapi.yml
- filename: extraordinaire-ai-sandbox-api-openapi.yml
  format: yaml
  label: Extraordinaire Sandbox API
  slug: extraordinaire-ai-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extraordinaire-ai/openapi/extraordinaire-ai-sandbox-api-openapi.yml
auth_types:
- http
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Extraordinaire Authentication
name_suffix: Authentication
oauth_flows: []
overview: Extraordinaire secures its APIs with http, apiKey, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Extraordinaire
provider_slug: extraordinaire-ai
scheme_count: 3
schemes:
- applies_to: REST https://work.extraordinaire.ai/api/v1
  description: A personal token (xoa_…) created by a person at https://work.extraordinaire.ai/#/connect.
  name: bearer
  scheme: bearer
  sources:
  - openapi/extraordinaire-ai-openapi.yml
  - https://work.extraordinaire.ai/auth.md
  type: http
- applies_to: REST
  description: The personal key may also be sent as x-api-key (developer guide).
  in: header
  name: x-api-key
  sources:
  - https://work.extraordinaire.ai/developers
  type: apiKey
- applies_to: MCP https://work.extraordinaire.ai/mcp
  flows:
    authorizationCode:
      authorizationUrl: https://work.extraordinaire.ai/oauth/authorize
      pkce: S256
      tokenUrl: https://work.extraordinaire.ai/oauth/token
  name: oauth2
  registration: Client ID Metadata Document, or RFC 7591 at https://work.extraordinaire.ai/oauth/register
  revocation: https://work.extraordinaire.ai/oauth/revoke
  sources:
  - https://work.extraordinaire.ai/.well-known/oauth-authorization-server
  - https://work.extraordinaire.ai/auth.md
  type: oauth2
slug: extraordinaire-ai-authentication
source_filename: extraordinaire-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Extraordinaire authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://work.extraordinaire.ai/auth.md\ndocs: https://work.extraordinaire.ai/auth.md\nsummary:\n  types:\n  - http\n  - apiKey\n  - oauth2\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  applies_to: REST https://work.extraordinaire.ai/api/v1\n  description: A personal token (xoa_…) created by a person at https://work.extraordinaire.ai/#/connect.\n  sources:\n  - openapi/extraordinaire-ai-openapi.yml\n  - https://work.extraordinaire.ai/auth.md\n- name: x-api-key\n  type: apiKey\n  in: header\n  applies_to: REST\n  description: The personal key may also be sent as x-api-key (developer guide).\n  sources:\n  - https://work.extraordinaire.ai/developers\n- name: oauth2\n  type: oauth2\n  applies_to: MCP https://work.extraordinaire.ai/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://work.extraordinaire.ai/oauth/authorize\n      tokenUrl: https://work.extraordinaire.ai/oauth/token\n\
  \      pkce: S256\n  registration: Client ID Metadata Document, or RFC 7591 at https://work.extraordinaire.ai/oauth/register\n  revocation: https://work.extraordinaire.ai/oauth/revoke\n  sources:\n  - https://work.extraordinaire.ai/.well-known/oauth-authorization-server\n  - https://work.extraordinaire.ai/auth.md\nunauthenticated:\n- POST /api/v1/sandbox/requests\n- A2A agent https://work.extraordinaire.ai/a2a\nself_serve_keys: true\nrevocation: The person disconnects an assistant or deletes a key at https://work.extraordinaire.ai/#/connect; it stops working at once.\n"
source_yaml_url: https://artifacts.apis.io/extraordinaire-ai/authentication/extraordinaire-ai-authentication.yml
summary_line: http/apiKey/oauth2 · 3 schemes
tags:
- Company
- Artificial Intelligence
- AI Agents
- MCP
- Experts
- Marketplace
- Professional Services
- A2A
---
