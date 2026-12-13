---
anonymous_access: false
api_key_in: []
api_specs:
- filename: url2md-io-authorize-api-openapi.yml
  format: yaml
  label: url2md Authorize API
  slug: url2md-io-authorize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2md-io/openapi/url2md-io-authorize-api-openapi.yml
- filename: url2md-io-favicon-svg-api-openapi.yml
  format: yaml
  label: url2md Favicon.svg API
  slug: url2md-io-favicon-svg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2md-io/openapi/url2md-io-favicon-svg-api-openapi.yml
- filename: url2md-io-health-api-openapi.yml
  format: yaml
  label: url2md Health API
  slug: url2md-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2md-io/openapi/url2md-io-health-api-openapi.yml
- filename: url2md-io-icon-png-api-openapi.yml
  format: yaml
  label: url2md Icon.png API
  slug: url2md-io-icon-png-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2md-io/openapi/url2md-io-icon-png-api-openapi.yml
- filename: url2md-io-icon-svg-api-openapi.yml
  format: yaml
  label: url2md Icon.svg API
  slug: url2md-io-icon-svg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2md-io/openapi/url2md-io-icon-svg-api-openapi.yml
- filename: url2md-io-llms-txt-api-openapi.yml
  format: yaml
  label: url2md Llms.txt API
  slug: url2md-io-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2md-io/openapi/url2md-io-llms-txt-api-openapi.yml
- filename: url2md-io-mcp-api-openapi.yml
  format: yaml
  label: url2md MCP API
  slug: url2md-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2md-io/openapi/url2md-io-mcp-api-openapi.yml
- filename: url2md-io-md-api-openapi.yml
  format: yaml
  label: url2md Md API
  slug: url2md-io-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2md-io/openapi/url2md-io-md-api-openapi.yml
- filename: url2md-io-oauth-api-openapi.yml
  format: yaml
  label: url2md OAuth API
  slug: url2md-io-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2md-io/openapi/url2md-io-oauth-api-openapi.yml
- filename: url2md-io-og-png-api-openapi.yml
  format: yaml
  label: url2md Og.png API
  slug: url2md-io-og-png-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2md-io/openapi/url2md-io-og-png-api-openapi.yml
- filename: url2md-io-openapi-json-api-openapi.yml
  format: yaml
  label: url2md Openapi.json API
  slug: url2md-io-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2md-io/openapi/url2md-io-openapi-json-api-openapi.yml
- filename: url2md-io-privacy-api-openapi.yml
  format: yaml
  label: url2md Privacy API
  slug: url2md-io-privacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2md-io/openapi/url2md-io-privacy-api-openapi.yml
- filename: url2md-io-register-api-openapi.yml
  format: yaml
  label: url2md Register API
  slug: url2md-io-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2md-io/openapi/url2md-io-register-api-openapi.yml
- filename: url2md-io-stats-api-openapi.yml
  format: yaml
  label: url2md Stats API
  slug: url2md-io-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2md-io/openapi/url2md-io-stats-api-openapi.yml
- filename: url2md-io-token-api-openapi.yml
  format: yaml
  label: url2md Token API
  slug: url2md-io-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2md-io/openapi/url2md-io-token-api-openapi.yml
- filename: url2md-io-url2md-api-openapi.yml
  format: yaml
  label: url2md Url2md API
  slug: url2md-io-url2md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2md-io/openapi/url2md-io-url2md-api-openapi.yml
- filename: url2md-io-well-known-api-openapi.yml
  format: yaml
  label: url2md .well Known API
  slug: url2md-io-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2md-io/openapi/url2md-io-well-known-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: derived
name: url2md Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: url2md secures its APIs with http and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: url2md
provider_slug: url2md-io
scheme_count: 3
schemes:
- description: The STATS_TOKEN secret. Operator only; no paid route uses it.
  name: statsToken
  scheme: bearer
  sources:
  - openapi/url2md-io-openapi.json
  type: http
- description: The STATS_TOKEN secret as the password (any username), so a browser prompts for it instead of it travelling in a URL.
  name: statsBasic
  scheme: basic
  sources:
  - openapi/url2md-io-openapi.json
  type: http
- description: 'OAuth 2.1 for the hosted MCP connector only. Discovery: /.well-known/oauth-authorization-server and /.well-known/oauth-protected-resource/mcp. Clients register at /register or carry a Client ID Metadata Document; PKCE S256 is required of every client; the user signs in with GitHub on the consent page. No paid route uses it: x402 is the only paid-access mechanism.'
  flows:
  - authorizationUrl: https://url2md.io/authorize
    flow: authorizationCode
    scopes: 1
    tokenUrl: https://url2md.io/token
  name: mcpOAuth
  sources:
  - openapi/url2md-io-openapi.json
  type: oauth2
slug: url2md-io-authentication
source_filename: url2md-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/url2md-io-openapi.json\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: statsToken\n  type: http\n  scheme: bearer\n  description: The STATS_TOKEN secret. Operator only; no paid route uses it.\n  sources:\n  - openapi/url2md-io-openapi.json\n- name: statsBasic\n  type: http\n  scheme: basic\n  description: The STATS_TOKEN secret as the password (any username), so a browser prompts for\n    it instead of it travelling in a URL.\n  sources:\n  - openapi/url2md-io-openapi.json\n- name: mcpOAuth\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://url2md.io/authorize\n    tokenUrl: https://url2md.io/token\n    scopes: 1\n  description: 'OAuth 2.1 for the hosted MCP connector only. Discovery: /.well-known/oauth-authorization-server\n    and /.well-known/oauth-protected-resource/mcp. Clients register at /register or carry a\n    Client ID\
  \ Metadata Document; PKCE S256 is required of every client; the user signs in with\n    GitHub on the consent page. No paid route uses it: x402 is the only paid-access mechanism.'\n  sources:\n  - openapi/url2md-io-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/url2md-io/authentication/url2md-io-authentication.yml
summary_line: http/oauth2 · 3 schemes
tags:
- Company
- Markdown
- Conversion
- Web
---
