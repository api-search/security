---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Webhound Authentication
name_suffix: Authentication
oauth_flows: []
overview: Webhound declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Webhound
provider_slug: webhound
scheme_count: 1
schemes:
- authorizationUrl: https://api.webhound.ai/api/v2/oauth/authorize
  bearer_methods:
  - header
  flow: authorizationCode
  issuer: https://api.webhound.ai/api/v2
  name: oauth2
  pkce: S256
  registrationUrl: https://api.webhound.ai/api/v2/oauth/register
  scopes:
  - webhound:api
  - webhound:mcp
  tokenUrl: https://api.webhound.ai/api/v2/oauth/token
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: webhound-authentication
source_filename: webhound-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: https://api.webhound.ai/.well-known/oauth-authorization-server\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  issuer: https://api.webhound.ai/api/v2\n  authorizationUrl: https://api.webhound.ai/api/v2/oauth/authorize\n  tokenUrl: https://api.webhound.ai/api/v2/oauth/token\n  registrationUrl: https://api.webhound.ai/api/v2/oauth/register\n  token_endpoint_auth_methods: [none]\n  bearer_methods: [header]\n  scopes: [webhound:api, webhound:mcp]\nsummary: >-\n  Derived verbatim from the RFC 8414 authorization-server metadata and RFC 9728 protected-resource metadata\n  served by api.webhound.ai: OAuth 2.0 authorization code with PKCE (S256), public clients (no client\n  secret), dynamic client registration endpoint advertised, bearer token in the Authorization header. No\n  provider documentation was reachable to confirm it (webhound.ai answers HTTP 402); none of these endpoints\n  were called.\n"
source_yaml_url: https://artifacts.apis.io/webhound/authentication/webhound-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Research Agents
- Generative AI
- Search
- Defunct
---
