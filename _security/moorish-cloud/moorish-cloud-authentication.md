---
anonymous_access: true
api_key_in: []
api_specs:
- filename: moorish-cloud-articles-api-openapi.yml
  format: yaml
  label: The Moorish Times Articles API
  slug: moorish-cloud-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moorish-cloud/openapi/moorish-cloud-articles-api-openapi.yml
- filename: moorish-cloud-catalog-api-openapi.yml
  format: yaml
  label: The Moorish Times Catalog API
  slug: moorish-cloud-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moorish-cloud/openapi/moorish-cloud-catalog-api-openapi.yml
- filename: moorish-cloud-changes-api-openapi.yml
  format: yaml
  label: The Moorish Times Changes API
  slug: moorish-cloud-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moorish-cloud/openapi/moorish-cloud-changes-api-openapi.yml
- filename: moorish-cloud-full-api-openapi.yml
  format: yaml
  label: The Moorish Times Full API
  slug: moorish-cloud-full-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moorish-cloud/openapi/moorish-cloud-full-api-openapi.yml
- filename: moorish-cloud-health-api-openapi.yml
  format: yaml
  label: The Moorish Times Health API
  slug: moorish-cloud-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moorish-cloud/openapi/moorish-cloud-health-api-openapi.yml
- filename: moorish-cloud-home-api-openapi.yml
  format: yaml
  label: The Moorish Times Home API
  slug: moorish-cloud-home-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moorish-cloud/openapi/moorish-cloud-home-api-openapi.yml
- filename: moorish-cloud-item-api-openapi.yml
  format: yaml
  label: The Moorish Times Item API
  slug: moorish-cloud-item-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moorish-cloud/openapi/moorish-cloud-item-api-openapi.yml
- filename: moorish-cloud-listings-api-openapi.yml
  format: yaml
  label: The Moorish Times Listings API
  slug: moorish-cloud-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moorish-cloud/openapi/moorish-cloud-listings-api-openapi.yml
- filename: moorish-cloud-news-api-openapi.yml
  format: yaml
  label: The Moorish Times News API
  slug: moorish-cloud-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moorish-cloud/openapi/moorish-cloud-news-api-openapi.yml
- filename: moorish-cloud-search-api-openapi.yml
  format: yaml
  label: The Moorish Times Search API
  slug: moorish-cloud-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moorish-cloud/openapi/moorish-cloud-search-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: The Moorish Times Authentication
name_suffix: Authentication
oauth_flows: []
overview: The Moorish Times declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: The Moorish Times
provider_slug: moorish-cloud
scheme_count: 2
schemes:
- applies_to:
  - https://moorishtimes.com/app-api/v1
  - https://mcp.moorish.cloud/mcp (reading tools)
  name: none
  note: It needs no key.
  type: none
- access_token_ttl_seconds: 900
  applies_to:
  - POST https://mcp.moorish.cloud/newsroom
  - send_to_newsroom (optional)
  assertion_ttl: 24 hours
  bearer_methods:
  - header
  flow: urn:ietf:params:oauth:grant-type:jwt-bearer
  identity_endpoint: https://mcp.moorish.cloud/agent/identity
  identity_types:
  - anonymous
  issuer: https://moorishtimes.com
  name: agentAuthJwtBearer
  revocation_endpoint: https://mcp.moorish.cloud/oauth2/revoke
  scopes:
  - newsroom:send
  token_endpoint: https://mcp.moorish.cloud/oauth2/token
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: moorish-cloud-authentication
source_filename: moorish-cloud-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- https://moorishtimes.com/auth.md\n- https://moorishtimes.com/.well-known/oauth-authorization-server\n- https://mcp.moorish.cloud/.well-known/oauth-protected-resource\ndocs: https://moorishtimes.com/auth.md\nsummary: 'Reading (read API, MCP reading tools, A2A, feeds) needs no credentials. Sending a message to the newsroom can use an OAuth 2.0 access token obtained by anonymous agentic registration: POST /agent/identity returns an identity assertion (24 hours), exchanged at the token endpoint with the JWT-bearer grant for a 15-minute Bearer token scoped newsroom:send. No user accounts, no refresh tokens.'\nschemes:\n- name: none\n  type: none\n  applies_to:\n  - https://moorishtimes.com/app-api/v1\n  - https://mcp.moorish.cloud/mcp (reading tools)\n  note: It needs no key.\n- name: agentAuthJwtBearer\n  type: oauth2\n  flow: urn:ietf:params:oauth:grant-type:jwt-bearer\n  issuer: https://moorishtimes.com\n  token_endpoint:\
  \ https://mcp.moorish.cloud/oauth2/token\n  revocation_endpoint: https://mcp.moorish.cloud/oauth2/revoke\n  identity_endpoint: https://mcp.moorish.cloud/agent/identity\n  identity_types:\n  - anonymous\n  token_endpoint_auth_methods:\n  - none\n  bearer_methods:\n  - header\n  scopes:\n  - newsroom:send\n  access_token_ttl_seconds: 900\n  assertion_ttl: 24 hours\n  applies_to:\n  - POST https://mcp.moorish.cloud/newsroom\n  - send_to_newsroom (optional)\nmetadata:\n  rfc8414: https://moorishtimes.com/.well-known/oauth-authorization-server\n  rfc9728:\n  - https://moorishtimes.com/.well-known/oauth-protected-resource\n  - https://mcp.moorish.cloud/.well-known/oauth-protected-resource\n"
source_yaml_url: https://artifacts.apis.io/moorish-cloud/authentication/moorish-cloud-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Media
- News
- Publishing
- Morocco
- Culture
- History
- MCP
- A2A
- Agents
---
