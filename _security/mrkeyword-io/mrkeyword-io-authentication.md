---
anonymous_access: false
api_key_in: []
api_specs:
- filename: mrkeyword-io-account-api-openapi.yml
  format: yaml
  label: MrKeyword Account API
  slug: mrkeyword-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mrkeyword-io/openapi/mrkeyword-io-account-api-openapi.yml
- filename: mrkeyword-io-backlinks-api-openapi.yml
  format: yaml
  label: MrKeyword Backlinks API
  slug: mrkeyword-io-backlinks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mrkeyword-io/openapi/mrkeyword-io-backlinks-api-openapi.yml
- filename: mrkeyword-io-domains-api-openapi.yml
  format: yaml
  label: MrKeyword Domains API
  slug: mrkeyword-io-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mrkeyword-io/openapi/mrkeyword-io-domains-api-openapi.yml
- filename: mrkeyword-io-keywords-api-openapi.yml
  format: yaml
  label: MrKeyword Keywords API
  slug: mrkeyword-io-keywords-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mrkeyword-io/openapi/mrkeyword-io-keywords-api-openapi.yml
- filename: mrkeyword-io-serp-api-openapi.yml
  format: yaml
  label: MrKeyword SERP API
  slug: mrkeyword-io-serp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mrkeyword-io/openapi/mrkeyword-io-serp-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: MrKeyword Authentication
name_suffix: Authentication
oauth_flows: []
overview: MrKeyword declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: MrKeyword
provider_slug: mrkeyword-io
scheme_count: 3
schemes:
- description: Keys start mkd_, are shown once and can be revoked at any time. Created in MrKeyword > Data API.
  header: 'Authorization: Bearer mkd_...'
  name: bearerAuth
  scheme: bearer
  source: https://mrkeyword.io/data-api
  surface: data-api
  token_prefix: mkd_
  type: http
- description: Alternative to the Authorization header (declared in the OpenAPI securitySchemes).
  header: x-api-key
  in: header
  name: apiKeyAuth
  source: openapi/mrkeyword-io-openapi.yml
  surface: data-api
  type: apiKey
- description: Tokens start mk_ and are shown once. MrKeyword stores only a SHA-256 hash, and you can revoke one any time. A token sees only the workspace it was made in. The same token works with the workspace REST endpoints under /api. Created in Settings, Connections, API & MCP Tokens.
  endpoint: https://app.mrkeyword.io/mcp
  name: workspaceToken
  permissions:
  - description: Tokens are read-only by default; read tools work with any token.
    name: read (default)
  - description: Action tools need a token created with the actions scope ticked. An existing token cannot gain it later.
    name: actions
  scheme: bearer
  source: https://mrkeyword.io/developers
  surface: mcp
  token_prefix: mk_
  type: http
slug: mrkeyword-io-authentication
source_filename: mrkeyword-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: MrKeyword authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://mrkeyword.io/data-api\ndocs: https://mrkeyword.io/data-api\ndocs_urls:\n- https://mrkeyword.io/data-api\n- https://mrkeyword.io/developers\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  surface: data-api\n  token_prefix: mkd_\n  header: 'Authorization: Bearer mkd_...'\n  description: Keys start mkd_, are shown once and can be revoked at any time. Created in MrKeyword > Data API.\n  source: https://mrkeyword.io/data-api\n- name: apiKeyAuth\n  type: apiKey\n  in: header\n  header: x-api-key\n  surface: data-api\n  description: Alternative to the Authorization header (declared in the OpenAPI securitySchemes).\n  source: openapi/mrkeyword-io-openapi.yml\n- name: workspaceToken\n  type: http\n  scheme: bearer\n  surface: mcp\n  token_prefix: mk_\n  endpoint: https://app.mrkeyword.io/mcp\n  description: Tokens start mk_ and are shown once. MrKeyword stores only a SHA-256 hash,\
  \ and you can revoke one any time. A token sees only the workspace it was made in. The same token works with the workspace REST endpoints under /api. Created in Settings, Connections, API & MCP Tokens.\n  permissions:\n  - name: read (default)\n    description: Tokens are read-only by default; read tools work with any token.\n  - name: actions\n    description: Action tools need a token created with the actions scope ticked. An existing token cannot gain it later.\n  source: https://mrkeyword.io/developers\noauth: false\nnote: No OAuth flow is documented for API access; the MCP server uses static bearer tokens (\"Choose No sign in under Authentication\" when adding the connector in Claude). Browser use is discouraged (\"call the API from your server\") although responses allow any origin.\n"
source_yaml_url: https://artifacts.apis.io/mrkeyword-io/authentication/mrkeyword-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- SEO
- Keyword Research
- Rank Tracking
- Site Audit
- Backlinks
- MCP
- AI Agents
---
