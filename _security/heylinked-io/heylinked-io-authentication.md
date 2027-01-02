---
anonymous_access: false
api_key_in: []
api_specs:
- filename: heylinked-io-campaigns-api-openapi.yml
  format: yaml
  label: HeyLinked Campaigns API
  slug: heylinked-io-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-campaigns-api-openapi.yml
- filename: heylinked-io-companies-api-openapi.yml
  format: yaml
  label: HeyLinked Companies API
  slug: heylinked-io-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-companies-api-openapi.yml
- filename: heylinked-io-crm-api-openapi.yml
  format: yaml
  label: HeyLinked CRM API
  slug: heylinked-io-crm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-crm-api-openapi.yml
- filename: heylinked-io-inquiries-api-openapi.yml
  format: yaml
  label: HeyLinked Inquiries API
  slug: heylinked-io-inquiries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-inquiries-api-openapi.yml
- filename: heylinked-io-lists-api-openapi.yml
  format: yaml
  label: HeyLinked Lists API
  slug: heylinked-io-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-lists-api-openapi.yml
- filename: heylinked-io-me-api-openapi.yml
  format: yaml
  label: HeyLinked Me API
  slug: heylinked-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-me-api-openapi.yml
- filename: heylinked-io-options-api-openapi.yml
  format: yaml
  label: HeyLinked Options API
  slug: heylinked-io-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-options-api-openapi.yml
- filename: heylinked-io-people-api-openapi.yml
  format: yaml
  label: HeyLinked People API
  slug: heylinked-io-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-people-api-openapi.yml
- filename: heylinked-io-replies-api-openapi.yml
  format: yaml
  label: HeyLinked Replies API
  slug: heylinked-io-replies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-replies-api-openapi.yml
- filename: heylinked-io-saved-searches-api-openapi.yml
  format: yaml
  label: HeyLinked Saved Searches API
  slug: heylinked-io-saved-searches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-saved-searches-api-openapi.yml
- filename: heylinked-io-signals-api-openapi.yml
  format: yaml
  label: HeyLinked Signals API
  slug: heylinked-io-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-signals-api-openapi.yml
- filename: heylinked-io-unlocks-api-openapi.yml
  format: yaml
  label: HeyLinked Unlocks API
  slug: heylinked-io-unlocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-unlocks-api-openapi.yml
- filename: heylinked-io-webhooks-api-openapi.yml
  format: yaml
  label: HeyLinked Webhooks API
  slug: heylinked-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-webhooks-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: HeyLinked Authentication
name_suffix: Authentication
oauth_flows: []
overview: HeyLinked secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: HeyLinked
provider_slug: heylinked-io
scheme_count: 2
schemes:
- description: 'API-Schlüssel hr_live_… oder ein OAuth-Zugang. Rechte: read, unlock, campaigns, signals.'
  header: 'Authorization: Bearer hr_live_…'
  key_prefix: hr_live_
  name: bearer
  notes:
  - Keys are created under Settings → API & MCP, shown only once, stored as a hash; revocation takes effect immediately.
  - A workspace can have 10 active keys. The same key works for REST and MCP.
  - Missing or revoked keys return 401.
  scheme: bearer
  sources:
  - openapi/heylinked-io-openapi.yml
  - https://heylinked.io/developers
  type: http
- authorization_endpoint: https://heylinked.io/api/oauth/authorize
  description: Claude and ChatGPT get a 401 on the first MCP call that points to the OAuth metadata; the person signs in at HeyLinked and confirms workspace and scopes. The CLI also signs in with OAuth and PKCE.
  flows:
  - authorization_code
  grant_types:
  - authorization_code
  - refresh_token
  name: oauth2-mcp
  pkce: S256
  registration_endpoint: https://heylinked.io/api/oauth/register
  sources:
  - https://heylinked.io/.well-known/oauth-authorization-server
  - https://heylinked.io/.well-known/oauth-protected-resource
  - https://heylinked.io/developers
  token_endpoint: https://heylinked.io/api/oauth/token
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: heylinked-io-authentication
source_filename: heylinked-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://heylinked.io/developers\ndocs: https://heylinked.io/developers\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: 'API-Schlüssel hr_live_… oder ein OAuth-Zugang. Rechte: read, unlock, campaigns, signals.'\n  key_prefix: hr_live_\n  header: 'Authorization: Bearer hr_live_…'\n  sources:\n  - openapi/heylinked-io-openapi.yml\n  - https://heylinked.io/developers\n  notes:\n  - Keys are created under Settings → API & MCP, shown only once, stored as a hash; revocation takes effect immediately.\n  - A workspace can have 10 active keys. The same key works for REST and MCP.\n  - Missing or revoked keys return 401.\n- name: oauth2-mcp\n  type: oauth2\n  flows:\n  - authorization_code\n  pkce: S256\n  authorization_endpoint: https://heylinked.io/api/oauth/authorize\n  token_endpoint: https://heylinked.io/api/oauth/token\n  registration_endpoint: https://heylinked.io/api/oauth/register\n\
  \  token_endpoint_auth_methods:\n  - none\n  grant_types:\n  - authorization_code\n  - refresh_token\n  description: Claude and ChatGPT get a 401 on the first MCP call that points to the OAuth metadata; the person signs in at HeyLinked and confirms workspace and scopes. The CLI also signs in with OAuth\n    and PKCE.\n  sources:\n  - https://heylinked.io/.well-known/oauth-authorization-server\n  - https://heylinked.io/.well-known/oauth-protected-resource\n  - https://heylinked.io/developers\n"
source_yaml_url: https://artifacts.apis.io/heylinked-io/authentication/heylinked-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Lead Generation
- Sales
- Outbound
- Email Marketing
- B2B Data
- MCP
- Switzerland
---
