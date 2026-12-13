---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vakantio-de-auth-api-openapi.yml
  format: yaml
  label: Vakantio Auth API
  slug: vakantio-de-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vakantio-de/openapi/vakantio-de-auth-api-openapi.yml
- filename: vakantio-de-blog-api-openapi.yml
  format: yaml
  label: Vakantio Blog API
  slug: vakantio-de-blog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vakantio-de/openapi/vakantio-de-blog-api-openapi.yml
- filename: vakantio-de-destination-api-openapi.yml
  format: yaml
  label: Vakantio Destination API
  slug: vakantio-de-destination-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vakantio-de/openapi/vakantio-de-destination-api-openapi.yml
- filename: vakantio-de-destinations-api-openapi.yml
  format: yaml
  label: Vakantio Destinations API
  slug: vakantio-de-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vakantio-de/openapi/vakantio-de-destinations-api-openapi.yml
- filename: vakantio-de-like-post-api-openapi.yml
  format: yaml
  label: Vakantio Like Post API
  slug: vakantio-de-like-post-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vakantio-de/openapi/vakantio-de-like-post-api-openapi.yml
- filename: vakantio-de-mcp-api-openapi.yml
  format: yaml
  label: Vakantio MCP API
  slug: vakantio-de-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vakantio-de/openapi/vakantio-de-mcp-api-openapi.yml
- filename: vakantio-de-posts-api-openapi.yml
  format: yaml
  label: Vakantio Posts API
  slug: vakantio-de-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vakantio-de/openapi/vakantio-de-posts-api-openapi.yml
- filename: vakantio-de-search-api-openapi.yml
  format: yaml
  label: Vakantio Search API
  slug: vakantio-de-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vakantio-de/openapi/vakantio-de-search-api-openapi.yml
- filename: vakantio-de-user-api-openapi.yml
  format: yaml
  label: Vakantio User API
  slug: vakantio-de-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vakantio-de/openapi/vakantio-de-user-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Vakantio Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Vakantio secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Vakantio
provider_slug: vakantio-de
scheme_count: 2
schemes:
- description: OAuth 2.1 authorization code + PKCE with dynamic client registration (https://api.vakantio.de/register). Used automatically by MCP clients.
  flows:
  - authorizationUrl: https://api.vakantio.de/authorize
    flow: authorizationCode
    scopes: 1
    tokenUrl: https://api.vakantio.de/token
  name: oauth2
  sources:
  - openapi/vakantio-de-openapi.json
  type: oauth2
- description: Vakantio session token, e.g. from `vakantio login` (loopback) or `vakantio login --device` (RFC 8628). Equivalent to an OAuth access token.
  name: bearerSession
  scheme: bearer
  sources:
  - openapi/vakantio-de-openapi.json
  type: http
slug: vakantio-de-authentication
source_filename: vakantio-de-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/vakantio-de-openapi.json\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.vakantio.de/authorize\n    tokenUrl: https://api.vakantio.de/token\n    scopes: 1\n  description: OAuth 2.1 authorization code + PKCE with dynamic client registration (https://api.vakantio.de/register).\n    Used automatically by MCP clients.\n  sources:\n  - openapi/vakantio-de-openapi.json\n- name: bearerSession\n  type: http\n  scheme: bearer\n  description: Vakantio session token, e.g. from `vakantio login` (loopback) or `vakantio login\n    --device` (RFC 8628). Equivalent to an OAuth access token.\n  sources:\n  - openapi/vakantio-de-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/vakantio-de/authentication/vakantio-de-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
---
