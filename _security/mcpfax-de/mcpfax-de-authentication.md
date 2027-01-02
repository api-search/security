---
anonymous_access: false
api_key_in: []
api_specs:
- filename: mcpfax-de-balance-api-openapi.yml
  format: yaml
  label: mcpfax Balance API
  slug: mcpfax-de-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcpfax-de/openapi/mcpfax-de-balance-api-openapi.yml
- filename: mcpfax-de-contacts-api-openapi.yml
  format: yaml
  label: mcpfax Contacts API
  slug: mcpfax-de-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcpfax-de/openapi/mcpfax-de-contacts-api-openapi.yml
- filename: mcpfax-de-fax-api-openapi.yml
  format: yaml
  label: mcpfax Fax API
  slug: mcpfax-de-fax-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcpfax-de/openapi/mcpfax-de-fax-api-openapi.yml
- filename: mcpfax-de-faxes-api-openapi.yml
  format: yaml
  label: mcpfax Faxes API
  slug: mcpfax-de-faxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcpfax-de/openapi/mcpfax-de-faxes-api-openapi.yml
auth_types:
- oauth2
- http-bearer-api-key
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: mcpfax Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: mcpfax secures its APIs with oauth2 and http-bearer-api-key across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: mcpfax
provider_slug: mcpfax-de
scheme_count: 2
schemes:
- flows:
  - authorizationUrl: https://mcpfax.de/oauth/authorize.php
    flow: authorizationCode
    scopes: 1
    tokenUrl: https://mcpfax.de/oauth/token.php
  name: oauth
  note: The repo README describes this as "OAuth 2.1 (PKCE) or API key". MCP clients sign in through OAuth on first use.
  pkce: true
  sources:
  - openapi/mcpfax-de-openapi.yml
  - https://raw.githubusercontent.com/Ploetzeneder/mcpfax/main/README.md
  type: oauth2
- env_var_in_examples: MCPFAX_API_KEY
  format: 'Authorization: Bearer mfx_…'
  header: Authorization
  issued_at: Account → API keys
  key_prefix: mfx_
  name: api_key_bearer
  note: Documented on the API page but not declared as a securityScheme in the OpenAPI, which lists only the oauth scheme. The docs say "API key or OAuth 2.1 token as Bearer token".
  scheme: bearer
  sources:
  - https://mcpfax.de/api.php
  type: http
slug: mcpfax-de-authentication
source_filename: mcpfax-de-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://mcpfax.de/api.php\ndocs: https://mcpfax.de/api.php\nsummary:\n  types:\n  - oauth2\n  - http-bearer-api-key\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: oauth\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://mcpfax.de/oauth/authorize.php\n    tokenUrl: https://mcpfax.de/oauth/token.php\n    scopes: 1\n  pkce: true\n  note: The repo README describes this as \"OAuth 2.1 (PKCE) or API key\". MCP clients sign in through OAuth on first use.\n  sources:\n  - openapi/mcpfax-de-openapi.yml\n  - https://raw.githubusercontent.com/Ploetzeneder/mcpfax/main/README.md\n- name: api_key_bearer\n  type: http\n  scheme: bearer\n  header: Authorization\n  format: 'Authorization: Bearer mfx_…'\n  key_prefix: mfx_\n  issued_at: Account → API keys\n  note: Documented on the API page but not declared as a securityScheme in the OpenAPI, which lists only the oauth scheme. The docs say \"API\
  \ key or OAuth 2.1 token as Bearer token\".\n  env_var_in_examples: MCPFAX_API_KEY\n  sources:\n  - https://mcpfax.de/api.php\n"
source_yaml_url: https://artifacts.apis.io/mcpfax-de/authentication/mcpfax-de-authentication.yml
summary_line: oauth2/http-bearer-api-key · 2 schemes
tags:
- Company
- Fax
- Online Fax
- MCP
- Messaging
- Communications
- Austria
---
