---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vamotalent-ai-contacts-api-openapi.yml
  format: yaml
  label: Vamo Contacts API
  slug: vamotalent-ai-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vamotalent-ai/openapi/vamotalent-ai-contacts-api-openapi.yml
- filename: vamotalent-ai-deep-research-api-openapi.yml
  format: yaml
  label: Vamo Deep Research API
  slug: vamotalent-ai-deep-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vamotalent-ai/openapi/vamotalent-ai-deep-research-api-openapi.yml
- filename: vamotalent-ai-developers-api-openapi.yml
  format: yaml
  label: Vamo Developers API
  slug: vamotalent-ai-developers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vamotalent-ai/openapi/vamotalent-ai-developers-api-openapi.yml
- filename: vamotalent-ai-discover-api-openapi.yml
  format: yaml
  label: Vamo Discover API
  slug: vamotalent-ai-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vamotalent-ai/openapi/vamotalent-ai-discover-api-openapi.yml
- filename: vamotalent-ai-pricing-api-openapi.yml
  format: yaml
  label: Vamo Pricing API
  slug: vamotalent-ai-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vamotalent-ai/openapi/vamotalent-ai-pricing-api-openapi.yml
- filename: vamotalent-ai-search-api-openapi.yml
  format: yaml
  label: Vamo Search API
  slug: vamotalent-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vamotalent-ai/openapi/vamotalent-ai-search-api-openapi.yml
- filename: vamotalent-ai-shortlists-api-openapi.yml
  format: yaml
  label: Vamo Shortlists API
  slug: vamotalent-ai-shortlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vamotalent-ai/openapi/vamotalent-ai-shortlists-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Vamo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vamo secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Vamo
provider_slug: vamotalent-ai
scheme_count: 2
schemes:
- alt_header: X-Api-Key
  description: A session token (member) or an API key prefixed with vamo_sk_ (agent).
  env_var: VAMO_API_KEY
  key_prefix: vamo_sk_
  name: bearerAuth
  obtain: Sign in at https://app.vamotalent.ai, open Settings, then API Keys, and choose Create key; the secret is shown once.
  scheme: bearer
  sources:
  - openapi/vamotalent-ai-openapi.yml
  type: http
- applies_to: https://mcp.vamotalent.ai/mcp/search
  authorization_endpoint: https://api.vamotalent.ai/oauth/authorize
  dynamic_client_registration: true
  flows:
  - authorization_code
  name: mcpOAuth
  pkce: S256
  registration_endpoint: https://api.vamotalent.ai/oauth/register
  sources:
  - https://api.vamotalent.ai/.well-known/oauth-authorization-server
  - https://vamotalent.com/agents/connect.md
  token_endpoint: https://api.vamotalent.ai/oauth/token
  type: oauth2
slug: vamotalent-ai-authentication
source_filename: vamotalent-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://api.vamotalent.ai/openapi.json\n- https://vamotalent.com/docs/help/sign-in-or-api-key\n- https://api.vamotalent.ai/.well-known/oauth-authorization-server\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: A session token (member) or an API key prefixed with vamo_sk_ (agent).\n  sources:\n  - openapi/vamotalent-ai-openapi.yml\n  key_prefix: vamo_sk_\n  alt_header: X-Api-Key\n  env_var: VAMO_API_KEY\n  obtain: Sign in at https://app.vamotalent.ai, open Settings, then API Keys, and choose Create key; the secret is shown once.\n- name: mcpOAuth\n  type: oauth2\n  flows:\n  - authorization_code\n  pkce: S256\n  dynamic_client_registration: true\n  authorization_endpoint: https://api.vamotalent.ai/oauth/authorize\n  token_endpoint: https://api.vamotalent.ai/oauth/token\n  registration_endpoint: https://api.vamotalent.ai/oauth/register\n  applies_to: https://mcp.vamotalent.ai/mcp/search\n\
  \  sources:\n  - https://api.vamotalent.ai/.well-known/oauth-authorization-server\n  - https://vamotalent.com/agents/connect.md\ndocs: https://vamotalent.com/docs/help/sign-in-or-api-key\n"
source_yaml_url: https://artifacts.apis.io/vamotalent-ai/authentication/vamotalent-ai-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Recruiting
- Developer Search
- GitHub
- Talent Sourcing
- Hiring
- MCP
- Artificial Intelligence
- Job
---
