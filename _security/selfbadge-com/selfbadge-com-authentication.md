---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: selfbadge-com-organizations-api-openapi.yml
  format: yaml
  label: SelfBadge Organizations API
  slug: selfbadge-com-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/selfbadge-com/openapi/selfbadge-com-organizations-api-openapi.yml
- filename: selfbadge-com-partners-api-openapi.yml
  format: yaml
  label: SelfBadge Partners API
  slug: selfbadge-com-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/selfbadge-com/openapi/selfbadge-com-partners-api-openapi.yml
- filename: selfbadge-com-people-api-openapi.yml
  format: yaml
  label: SelfBadge People API
  slug: selfbadge-com-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/selfbadge-com/openapi/selfbadge-com-people-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: derived
name: SelfBadge Authentication
name_suffix: Authentication
oauth_flows:
- clientCredentials
overview: SelfBadge secures its APIs with apiKey, http, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the clientCredentials flow(s).
provider_name: SelfBadge
provider_slug: selfbadge-com
scheme_count: 3
schemes:
- description: Optional. A free SelfBadge API key (sbk_...) from https://selfbadge.com/account raises the limit to 5000 calls an hour.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/selfbadge-com-openapi.yml
  type: http
- description: Optional. The same API key, in this header instead of Authorization.
  in: header
  name: apiKeyHeader
  parameter: X-API-Key
  sources:
  - openapi/selfbadge-com-openapi.yml
  type: apiKey
- description: For partners only (a client from SelfBadge). Client credentials at https://selfbadge.com/oauth/token; metadata at https://selfbadge.com/.well-known/oauth-authorization-server.
  flows:
  - flow: clientCredentials
    scopes: 7
    tokenUrl: https://selfbadge.com/oauth/token
  name: partnerOAuth
  sources:
  - openapi/selfbadge-com-openapi.yml
  type: oauth2
slug: selfbadge-com-authentication
source_filename: selfbadge-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/selfbadge-com-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\n  oauth2_flows:\n  - clientCredentials\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: Optional. A free SelfBadge API key (sbk_...) from https://selfbadge.com/account\n    raises the limit to 5000 calls an hour.\n  sources:\n  - openapi/selfbadge-com-openapi.yml\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: Optional. The same API key, in this header instead of Authorization.\n  sources:\n  - openapi/selfbadge-com-openapi.yml\n- name: partnerOAuth\n  type: oauth2\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://selfbadge.com/oauth/token\n    scopes: 7\n  description: For partners only (a client from SelfBadge). Client credentials at https://selfbadge.com/oauth/token;\n    metadata at https://selfbadge.com/.well-known/oauth-authorization-server.\n\
  \  sources:\n  - openapi/selfbadge-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/selfbadge-com/authentication/selfbadge-com-authentication.yml
summary_line: apiKey/http/oauth2 · 3 schemes
tags:
- Verified Profiles
- AI Check
- Structured Data
- Person Schema
- Organization Profiles
---
