---
anonymous_access: false
api_key_in: []
api_specs:
- filename: anywhere-calendar-api-openapi.yml
  format: yaml
  label: Anywhere Calendar API
  slug: anywhere-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anywhere/openapi/anywhere-calendar-api-openapi.yml
- filename: anywhere-chats-api-openapi.yml
  format: yaml
  label: Anywhere Chats API
  slug: anywhere-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anywhere/openapi/anywhere-chats-api-openapi.yml
- filename: anywhere-friends-api-openapi.yml
  format: yaml
  label: Anywhere Friends API
  slug: anywhere-friends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anywhere/openapi/anywhere-friends-api-openapi.yml
- filename: anywhere-history-api-openapi.yml
  format: yaml
  label: Anywhere History API
  slug: anywhere-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anywhere/openapi/anywhere-history-api-openapi.yml
- filename: anywhere-location-api-openapi.yml
  format: yaml
  label: Anywhere Location API
  slug: anywhere-location-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anywhere/openapi/anywhere-location-api-openapi.yml
- filename: anywhere-map-api-openapi.yml
  format: yaml
  label: Anywhere Map API
  slug: anywhere-map-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anywhere/openapi/anywhere-map-api-openapi.yml
- filename: anywhere-person-api-openapi.yml
  format: yaml
  label: Anywhere Person API
  slug: anywhere-person-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anywhere/openapi/anywhere-person-api-openapi.yml
- filename: anywhere-places-api-openapi.yml
  format: yaml
  label: Anywhere Places API
  slug: anywhere-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anywhere/openapi/anywhere-places-api-openapi.yml
- filename: anywhere-tags-api-openapi.yml
  format: yaml
  label: Anywhere Tags API
  slug: anywhere-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anywhere/openapi/anywhere-tags-api-openapi.yml
- filename: anywhere-watches-api-openapi.yml
  format: yaml
  label: Anywhere Watches API
  slug: anywhere-watches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anywhere/openapi/anywhere-watches-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Anywhere Authentication
name_suffix: Authentication
oauth_flows: []
overview: Anywhere secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Anywhere
provider_slug: anywhere
scheme_count: 2
schemes:
- description: 'A personal token (anyw_pat_…) the person made in the Anywhere app (Agents > Other > Copy access key). Sent as "Authorization: Bearer anyw_pat_…" on every REST and MCP request; a token in a query string or body is never read. An account holds up to 10 tokens at once; revoking one in the app makes its next call answer 401 invalid_token.'
  header: Authorization
  name: personalToken
  prefix: anyw_pat_
  scheme: bearer
  sources:
  - openapi/anywhere-openapi.yml
  - https://github.com/fenn-chat/anywhere-api#getting-a-token
  type: http
- description: Registered ChatGPT and Muse clients use browser OAuth on /mcp (Claude connectors use /claude/mcp, Grok Bot /grok/mcp); each flow asks the person to confirm their Anywhere phone number. Authorization-code with PKCE (S256) and refresh tokens, public clients (token_endpoint_auth_method none), dynamic client registration and client ID metadata documents advertised. Not declared in the OpenAPI securitySchemes.
  flows:
    authorizationCode:
      authorizationUrl: https://anywhere.place/oauth/authorize
      refreshUrl: https://anywhere.place/oauth/token
      registrationUrl: https://anywhere.place/oauth/register
      revocationUrl: https://anywhere.place/oauth/revoke
      scopes:
        anywhere: All capabilities share one scope
      tokenUrl: https://anywhere.place/oauth/token
  issuer: https://anywhere.fenn.chat
  name: oauth
  pkce: S256
  sources:
  - https://anywhere.place/.well-known/oauth-authorization-server
  - https://anywhere.place/.well-known/oauth-protected-resource
  - https://github.com/fenn-chat/anywhere-api#authentication
  type: oauth2
slug: anywhere-authentication
source_filename: anywhere-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource: https://github.com/fenn-chat/anywhere-api#authentication\ndocs: https://github.com/fenn-chat/anywhere-api#getting-a-token\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: personalToken\n  type: http\n  scheme: bearer\n  description: 'A personal token (anyw_pat_…) the person made in the Anywhere app (Agents > Other > Copy access key). Sent as \"Authorization: Bearer anyw_pat_…\" on every REST and MCP request; a token in a query string or body is never read. An account holds up to 10 tokens at once; revoking one in the app makes its next call answer 401 invalid_token.'\n  header: Authorization\n  prefix: anyw_pat_\n  sources:\n  - openapi/anywhere-openapi.yml\n  - https://github.com/fenn-chat/anywhere-api#getting-a-token\n- name: oauth\n  type: oauth2\n  description: Registered ChatGPT and Muse clients use browser OAuth on /mcp (Claude connectors use /claude/mcp, Grok Bot /grok/mcp); each flow asks the person to confirm\
  \ their Anywhere phone number. Authorization-code with PKCE (S256) and refresh tokens, public clients (token_endpoint_auth_method none), dynamic client registration and client ID metadata documents advertised. Not declared in the OpenAPI securitySchemes.\n  flows:\n    authorizationCode:\n      authorizationUrl: https://anywhere.place/oauth/authorize\n      tokenUrl: https://anywhere.place/oauth/token\n      refreshUrl: https://anywhere.place/oauth/token\n      revocationUrl: https://anywhere.place/oauth/revoke\n      registrationUrl: https://anywhere.place/oauth/register\n      scopes:\n        anywhere: All capabilities share one scope\n  pkce: S256\n  issuer: https://anywhere.fenn.chat\n  sources:\n  - https://anywhere.place/.well-known/oauth-authorization-server\n  - https://anywhere.place/.well-known/oauth-protected-resource\n  - https://github.com/fenn-chat/anywhere-api#authentication\nunauthenticated_response: '401 with WWW-Authenticate: Bearer realm=\"anywhere\"'\ncors: The API\
  \ sends no CORS headers; tokens belong in agents, servers and scripts, never in web pages.\n"
source_yaml_url: https://artifacts.apis.io/anywhere/authentication/anywhere-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Maps
- Location Sharing
- AI Agents
- Consumer App
- Social
- Y Combinator
---
