---
anonymous_access: false
api_key_in: []
api_specs:
- filename: talus-bio-balance-api-openapi.yml
  format: yaml
  label: Talus Bio Balance API
  slug: talus-bio-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talus-bio/openapi/talus-bio-balance-api-openapi.yml
- filename: talus-bio-compound-collections-api-openapi.yml
  format: yaml
  label: Talus Bio Compound Collections API
  slug: talus-bio-compound-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talus-bio/openapi/talus-bio-compound-collections-api-openapi.yml
- filename: talus-bio-proteins-api-openapi.yml
  format: yaml
  label: Talus Bio Proteins API
  slug: talus-bio-proteins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talus-bio/openapi/talus-bio-proteins-api-openapi.yml
- filename: talus-bio-reference-api-openapi.yml
  format: yaml
  label: Talus Bio Reference API
  slug: talus-bio-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talus-bio/openapi/talus-bio-reference-api-openapi.yml
- filename: talus-bio-screens-api-openapi.yml
  format: yaml
  label: Talus Bio Screens API
  slug: talus-bio-screens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talus-bio/openapi/talus-bio-screens-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Talus Bio Authentication
name_suffix: Authentication
oauth_flows: []
overview: Talus Bio secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Talus Bio
provider_slug: talus-bio
scheme_count: 2
schemes:
- applies_to:
  - REST
  - MCP
  description: 'API key created at https://ptarmigan.app/api-keys, sent as Authorization: Bearer <key> on REST and MCP requests. Shown once; an account can have 2 active keys.'
  name: HTTPBearer
  scheme: bearer
  sources:
  - openapi/talus-bio-openapi.yml
  type: http
- applies_to:
  - MCP
  authorization_endpoint: https://prolific-genius-22.authkit.app/oauth2/authorize
  flows:
  - authorization_code (PKCE S256)
  - device_code
  - refresh_token
  - token-exchange
  issuer: https://prolific-genius-22.authkit.app
  name: MCP OAuth sign-in
  note: Sign-in gives an AI app the MCP tools only; a sign-in sent to REST is refused with forbidden. Client ID metadata documents supported.
  protected_resource_metadata: https://ptarmigan.app/.well-known/oauth-protected-resource
  scopes_supported:
  - email
  - offline_access
  - openid
  - profile
  sources:
  - https://ptarmigan.app/.well-known/oauth-authorization-server
  - https://ptarmigan.app/docs/agents
  token_endpoint: https://prolific-genius-22.authkit.app/oauth2/token
  type: oauth2
slug: talus-bio-authentication
source_filename: talus-bio-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- openapi/talus-bio-openapi.yml\n- https://ptarmigan.app/docs/agents\n- https://ptarmigan.app/.well-known/oauth-authorization-server\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: HTTPBearer\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/talus-bio-openapi.yml\n  description: 'API key created at https://ptarmigan.app/api-keys, sent as Authorization: Bearer <key> on REST and MCP requests. Shown once; an account can have 2 active keys.'\n  applies_to:\n  - REST\n  - MCP\n- name: MCP OAuth sign-in\n  type: oauth2\n  applies_to:\n  - MCP\n  flows:\n  - authorization_code (PKCE S256)\n  - device_code\n  - refresh_token\n  - token-exchange\n  issuer: https://prolific-genius-22.authkit.app\n  authorization_endpoint: https://prolific-genius-22.authkit.app/oauth2/authorize\n  token_endpoint: https://prolific-genius-22.authkit.app/oauth2/token\n  protected_resource_metadata: https://ptarmigan.app/.well-known/oauth-protected-resource\n\
  \  scopes_supported:\n  - email\n  - offline_access\n  - openid\n  - profile\n  note: Sign-in gives an AI app the MCP tools only; a sign-in sent to REST is refused with forbidden. Client ID metadata documents supported.\n  sources:\n  - https://ptarmigan.app/.well-known/oauth-authorization-server\n  - https://ptarmigan.app/docs/agents\ndocs: https://ptarmigan.app/docs/agents\n"
source_yaml_url: https://artifacts.apis.io/talus-bio/authentication/talus-bio-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Drug Discovery
- Biotechnology
- Artificial Intelligence
- Proteomics
- Machine Learning
- MCP
- Life Sciences
---
