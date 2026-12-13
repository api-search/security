---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: potarix-com-account-api-openapi.yml
  format: yaml
  label: Potarix Account API
  slug: potarix-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potarix-com/openapi/potarix-com-account-api-openapi.yml
- filename: potarix-com-admin-api-openapi.yml
  format: yaml
  label: Potarix Admin API
  slug: potarix-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potarix-com/openapi/potarix-com-admin-api-openapi.yml
- filename: potarix-com-billing-api-openapi.yml
  format: yaml
  label: Potarix Billing API
  slug: potarix-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potarix-com/openapi/potarix-com-billing-api-openapi.yml
- filename: potarix-com-enrich-api-openapi.yml
  format: yaml
  label: Potarix Enrich API
  slug: potarix-com-enrich-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potarix-com/openapi/potarix-com-enrich-api-openapi.yml
- filename: potarix-com-enrichment-api-openapi.yml
  format: yaml
  label: Potarix Enrichment API
  slug: potarix-com-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potarix-com/openapi/potarix-com-enrichment-api-openapi.yml
- filename: potarix-com-health-api-openapi.yml
  format: yaml
  label: Potarix Health API
  slug: potarix-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potarix-com/openapi/potarix-com-health-api-openapi.yml
- filename: potarix-com-ledger-api-openapi.yml
  format: yaml
  label: Potarix Ledger API
  slug: potarix-com-ledger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potarix-com/openapi/potarix-com-ledger-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: derived
name: Potarix Authentication
name_suffix: Authentication
oauth_flows:
- clientCredentials
overview: Potarix secures its APIs with apiKey, http, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the clientCredentials flow(s).
provider_name: Potarix
provider_slug: potarix-com
scheme_count: 3
schemes:
- description: 'Potarix Enricher API key. Send it as: Authorization: Bearer ptk_live_xxx. Mint one with POST /auth/signup or POST /auth/api-keys.'
  name: ApiKeyAuth
  scheme: bearer
  sources:
  - openapi/potarix-com-enricher.yaml
  type: http
- description: 'OAuth 2.0 client-credentials flow (RFC 6749 section 4.4) for agents that prefer short-lived bearer tokens. Use your ptk_live_ API key as the client_secret (client_id is the key prefix). The minted access token resolves to the same account and credit balance as the API key. Discovery: /.well-known/oauth-authorization-server (RFC 8414) and /.well-known/oauth-protected-resource (RFC 9728).'
  flows:
  - flow: clientCredentials
    scopes: 3
    tokenUrl: https://api.potarix.com/enricher/oauth/token
  name: OAuth2ClientCredentials
  sources:
  - openapi/potarix-com-enricher.yaml
  type: oauth2
- in: header
  name: APIKeyHeader
  parameter: X-API-Key
  sources:
  - openapi/potarix-com-openapi.json
  type: apiKey
slug: potarix-com-authentication
source_filename: potarix-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/potarix-com-enricher.yaml, openapi/potarix-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\n  oauth2_flows:\n  - clientCredentials\nschemes:\n- name: ApiKeyAuth\n  type: http\n  scheme: bearer\n  description: 'Potarix Enricher API key. Send it as: Authorization: Bearer ptk_live_xxx. Mint\n    one with POST /auth/signup or POST /auth/api-keys.'\n  sources:\n  - openapi/potarix-com-enricher.yaml\n- name: OAuth2ClientCredentials\n  type: oauth2\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://api.potarix.com/enricher/oauth/token\n    scopes: 3\n  description: 'OAuth 2.0 client-credentials flow (RFC 6749 section 4.4) for agents that prefer\n    short-lived bearer tokens. Use your ptk_live_ API key as the client_secret (client_id is\n    the key prefix). The minted access token resolves to the same account and credit balance\n    as the API key. Discovery: /.well-known/oauth-authorization-server\
  \ (RFC 8414) and /.well-known/oauth-protected-resource\n    (RFC 9728).'\n  sources:\n  - openapi/potarix-com-enricher.yaml\n- name: APIKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/potarix-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/potarix-com/authentication/potarix-com-authentication.yml
summary_line: apiKey/http/oauth2 · 3 schemes
tags:
- Company
- Data
- Startups
- Funding
- Research
---
