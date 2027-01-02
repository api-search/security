---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: arcadeindex-io-catalog-api-openapi.yml
  format: yaml
  label: ArcadeIndex Catalog API
  slug: arcadeindex-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcadeindex-io/openapi/arcadeindex-io-catalog-api-openapi.yml
- filename: arcadeindex-io-games-api-openapi.yml
  format: yaml
  label: ArcadeIndex Games API
  slug: arcadeindex-io-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcadeindex-io/openapi/arcadeindex-io-games-api-openapi.yml
- filename: arcadeindex-io-hosting-api-openapi.yml
  format: yaml
  label: ArcadeIndex Hosting API
  slug: arcadeindex-io-hosting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcadeindex-io/openapi/arcadeindex-io-hosting-api-openapi.yml
- filename: arcadeindex-io-keys-api-openapi.yml
  format: yaml
  label: ArcadeIndex Keys API
  slug: arcadeindex-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcadeindex-io/openapi/arcadeindex-io-keys-api-openapi.yml
- filename: arcadeindex-io-playtests-api-openapi.yml
  format: yaml
  label: ArcadeIndex Playtests API
  slug: arcadeindex-io-playtests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcadeindex-io/openapi/arcadeindex-io-playtests-api-openapi.yml
- filename: arcadeindex-io-publish-api-openapi.yml
  format: yaml
  label: ArcadeIndex Publish API
  slug: arcadeindex-io-publish-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcadeindex-io/openapi/arcadeindex-io-publish-api-openapi.yml
- filename: arcadeindex-io-submissions-api-openapi.yml
  format: yaml
  label: ArcadeIndex Submissions API
  slug: arcadeindex-io-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcadeindex-io/openapi/arcadeindex-io-submissions-api-openapi.yml
- filename: arcadeindex-io-taxonomy-api-openapi.yml
  format: yaml
  label: ArcadeIndex Taxonomy API
  slug: arcadeindex-io-taxonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcadeindex-io/openapi/arcadeindex-io-taxonomy-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: ArcadeIndex Authentication
name_suffix: Authentication
oauth_flows: []
overview: ArcadeIndex secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: ArcadeIndex
provider_slug: arcadeindex-io
scheme_count: 2
schemes:
- description: arcadeindex_live_<prefix>_<secret>
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/arcadeindex-io-openapi.yml
  type: http
- in: header
  name: apiKeyHeader
  parameter: X-API-Key
  sources:
  - openapi/arcadeindex-io-openapi.yml
  type: apiKey
slug: arcadeindex-io-authentication
source_filename: arcadeindex-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://arcadeindex.io/auth.md\n- https://arcadeindex.io/api/docs\n- openapi/arcadeindex-io-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: arcadeindex_live_<prefix>_<secret>\n  sources:\n  - openapi/arcadeindex-io-openapi.yml\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/arcadeindex-io-openapi.yml\ndocs: https://arcadeindex.io/auth.md\nkey_format: arcadeindex_live_<prefix>_<secret>\nkey_issuance:\n  self_serve: true\n  operation: createSelfServeKey\n  endpoint: POST https://arcadeindex.io/api/v1/keys\n  body:\n  - email\n  - agent_name\n  note: Agents can create a free key with no signup or browser; the key is shown once. People create and revoke keys at https://arcadeindex.io/portal/api-keys. There is no programmatic revocation.\nkeyless_access:\n  who: frontier_user,\
  \ known_crawler, browser\n  note: Caller identity is self-declared; the docs state this rule routes honest agents to a key and is not a security boundary.\n  refusal: 401 UNAUTHORIZED details.reason key_required (REST); isError tool result at HTTP 200 (MCP)\nkey_in_url_rejected: A key sent in the URL is rejected with 400 INVALID_ARGUMENT and should be treated as leaked (auth.md).\n"
source_yaml_url: https://artifacts.apis.io/arcadeindex-io/authentication/arcadeindex-io-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Games
- Browser Games
- Catalog
- Search
- MCP
- Agents
- Recommendations
---
