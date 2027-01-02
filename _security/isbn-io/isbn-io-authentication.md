---
anonymous_access: false
api_key_in: []
api_specs:
- filename: isbn-io-barcode-api-openapi.yml
  format: yaml
  label: isbn.io Barcode API
  slug: isbn-io-barcode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isbn-io/openapi/isbn-io-barcode-api-openapi.yml
- filename: isbn-io-citations-api-openapi.yml
  format: yaml
  label: isbn.io Citations API
  slug: isbn-io-citations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isbn-io/openapi/isbn-io-citations-api-openapi.yml
- filename: isbn-io-downloads-api-openapi.yml
  format: yaml
  label: isbn.io Downloads API
  slug: isbn-io-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isbn-io/openapi/isbn-io-downloads-api-openapi.yml
- filename: isbn-io-records-api-openapi.yml
  format: yaml
  label: isbn.io Records API
  slug: isbn-io-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isbn-io/openapi/isbn-io-records-api-openapi.yml
- filename: isbn-io-search-api-openapi.yml
  format: yaml
  label: isbn.io Search API
  slug: isbn-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isbn-io/openapi/isbn-io-search-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: isbn.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: isbn.io secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: isbn.io
provider_slug: isbn-io
scheme_count: 2
schemes:
- description: An API key, isbn_live_ and 64 hex digits. Anyone signed in can create a free one in their account, and Pro, Bulk and Research come with one.
  header: 'Authorization: Bearer <key>'
  key_prefix: isbn_live_
  name: bearerAuth
  obtain: https://isbn.io/account
  scheme: bearer
  sources:
  - openapi/isbn-io-openapi.yml
  - https://isbn.io/api
  type: http
- applies_to: https://isbn.io/mcp
  description: MCP sign-in is OAuth 2.1 with PKCE and dynamic client registration; listing the tools needs no token, a call without one is answered 401 with a challenge.
  dynamic_client_registration: true
  flows:
    authorizationCode:
      authorizationUrl: https://isbn.io/oauth/authorize
      scopes:
        lookup: scope advertised in the authorization server metadata
      tokenUrl: https://isbn.io/oauth/token
  metadata:
  - https://isbn.io/.well-known/oauth-protected-resource/mcp
  - https://isbn.io/.well-known/oauth-authorization-server
  name: mcpOAuth
  pkce: S256
  sources:
  - https://isbn.io/docs/mcp
  - https://isbn.io/.well-known/oauth-authorization-server
  type: oauth2
slug: isbn-io-authentication
source_filename: isbn-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://isbn.io/api\ndocs: https://isbn.io/api\nsummary:\n  types:\n  - http\n  - oauth2\n  anonymous_access: Single-ISBN record, citation and barcode endpoints need no key; /lookup and /search.json answer\n    401 without one.\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: An API key, isbn_live_ and 64 hex digits. Anyone signed in can create a free one in their account,\n    and Pro, Bulk and Research come with one.\n  header: 'Authorization: Bearer <key>'\n  key_prefix: isbn_live_\n  obtain: https://isbn.io/account\n  sources:\n  - openapi/isbn-io-openapi.yml\n  - https://isbn.io/api\n- name: mcpOAuth\n  type: oauth2\n  applies_to: https://isbn.io/mcp\n  description: MCP sign-in is OAuth 2.1 with PKCE and dynamic client registration; listing the tools needs no token,\n    a call without one is answered 401 with a challenge.\n  flows:\n    authorizationCode:\n      authorizationUrl: https://isbn.io/oauth/authorize\n\
  \      tokenUrl: https://isbn.io/oauth/token\n      scopes:\n        lookup: scope advertised in the authorization server metadata\n  pkce: S256\n  dynamic_client_registration: true\n  metadata:\n  - https://isbn.io/.well-known/oauth-protected-resource/mcp\n  - https://isbn.io/.well-known/oauth-authorization-server\n  sources:\n  - https://isbn.io/docs/mcp\n  - https://isbn.io/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/isbn-io/authentication/isbn-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Books
- ISBN
- Bibliographic Data
- Library
- Metadata
- Open Data
- Citations
- MCP
---
