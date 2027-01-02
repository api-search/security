---
anonymous_access: false
api_key_in: []
api_specs:
- filename: daosearch-io-booklists-api-openapi.yml
  format: yaml
  label: DaoSearch Booklists API
  slug: daosearch-io-booklists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daosearch-io/openapi/daosearch-io-booklists-api-openapi.yml
- filename: daosearch-io-books-api-openapi.yml
  format: yaml
  label: DaoSearch Books API
  slug: daosearch-io-books-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daosearch-io/openapi/daosearch-io-books-api-openapi.yml
- filename: daosearch-io-genres-api-openapi.yml
  format: yaml
  label: DaoSearch Genres API
  slug: daosearch-io-genres-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daosearch-io/openapi/daosearch-io-genres-api-openapi.yml
- filename: daosearch-io-limits-api-openapi.yml
  format: yaml
  label: DaoSearch Limits API
  slug: daosearch-io-limits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daosearch-io/openapi/daosearch-io-limits-api-openapi.yml
- filename: daosearch-io-me-api-openapi.yml
  format: yaml
  label: DaoSearch Me API
  slug: daosearch-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daosearch-io/openapi/daosearch-io-me-api-openapi.yml
- filename: daosearch-io-rankings-api-openapi.yml
  format: yaml
  label: DaoSearch Rankings API
  slug: daosearch-io-rankings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daosearch-io/openapi/daosearch-io-rankings-api-openapi.yml
- filename: daosearch-io-search-api-openapi.yml
  format: yaml
  label: DaoSearch Search API
  slug: daosearch-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daosearch-io/openapi/daosearch-io-search-api-openapi.yml
- filename: daosearch-io-sources-api-openapi.yml
  format: yaml
  label: DaoSearch Sources API
  slug: daosearch-io-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daosearch-io/openapi/daosearch-io-sources-api-openapi.yml
- filename: daosearch-io-tags-api-openapi.yml
  format: yaml
  label: DaoSearch Tags API
  slug: daosearch-io-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daosearch-io/openapi/daosearch-io-tags-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: DaoSearch Authentication
name_suffix: Authentication
oauth_flows: []
overview: DaoSearch secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: DaoSearch
provider_slug: daosearch-io
scheme_count: 2
schemes:
- cors: cross-origin calls from another site's page are refused
  description: Your API key from https://daosearch.io/me/account, starting ds_live_. An account has one; regenerating it there stops the old key at once. Never send it in the URL.
  issued_at: https://daosearch.io/me/account
  key_prefix: ds_live_
  name: bearerKey
  one_key_per_account: true
  placement: 'Authorization: Bearer <key> header; ?key= and ?api_key= are refused with a 400'
  rotation: '"Regenerate" replaces it and stops the old one at once; "Revoke" stops it.'
  scheme: bearer
  sources:
  - openapi/daosearch-io-openapi.yml
  type: http
- applies_to: https://daosearch.io/mcp
  authorization_endpoint: https://daosearch.io/oauth/authorize
  flows:
  - authorization_code
  - refresh_token
  name: mcp-oauth
  pkce: S256
  registration_endpoint: https://daosearch.io/oauth/register
  scopes:
  - catalog
  - library
  sources:
  - https://daosearch.io/.well-known/oauth-authorization-server
  - https://daosearch.io/.well-known/oauth-protected-resource
  token_endpoint: https://daosearch.io/oauth/token
  type: oauth2
slug: daosearch-io-authentication
source_filename: daosearch-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://daosearch.io/developers#authentication\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearerKey\n  type: http\n  scheme: bearer\n  description: Your API key from https://daosearch.io/me/account, starting ds_live_. An account has one; regenerating it there stops the old key at once. Never send it in the URL.\n  sources:\n  - openapi/daosearch-io-openapi.yml\n  key_prefix: ds_live_\n  placement: 'Authorization: Bearer <key> header; ?key= and ?api_key= are refused with a 400'\n  one_key_per_account: true\n  rotation: '\"Regenerate\" replaces it and stops the old one at once; \"Revoke\" stops it.'\n  issued_at: https://daosearch.io/me/account\n  cors: cross-origin calls from another site's page are refused\n- name: mcp-oauth\n  type: oauth2\n  applies_to: https://daosearch.io/mcp\n  flows:\n  - authorization_code\n  - refresh_token\n  pkce: S256\n  authorization_endpoint: https://daosearch.io/oauth/authorize\n\
  \  token_endpoint: https://daosearch.io/oauth/token\n  registration_endpoint: https://daosearch.io/oauth/register\n  scopes:\n  - catalog\n  - library\n  sources:\n  - https://daosearch.io/.well-known/oauth-authorization-server\n  - https://daosearch.io/.well-known/oauth-protected-resource\ndocs: https://daosearch.io/developers#authentication\n"
source_yaml_url: https://artifacts.apis.io/daosearch-io/authentication/daosearch-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Books
- Web Novels
- Chinese Literature
- Search
- Rankings
- Catalog
- MCP
- Read Only
- Publishing
---
