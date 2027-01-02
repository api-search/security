---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: logspot-io-actions-api-openapi.yml
  format: yaml
  label: Leapio Actions API
  slug: logspot-io-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logspot-io/openapi/logspot-io-actions-api-openapi.yml
- filename: logspot-io-analytics-api-openapi.yml
  format: yaml
  label: Leapio Analytics API
  slug: logspot-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logspot-io/openapi/logspot-io-analytics-api-openapi.yml
- filename: logspot-io-companies-api-openapi.yml
  format: yaml
  label: Leapio Companies API
  slug: logspot-io-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logspot-io/openapi/logspot-io-companies-api-openapi.yml
- filename: logspot-io-consent-api-openapi.yml
  format: yaml
  label: Leapio Consent API
  slug: logspot-io-consent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logspot-io/openapi/logspot-io-consent-api-openapi.yml
- filename: logspot-io-events-api-openapi.yml
  format: yaml
  label: Leapio Events API
  slug: logspot-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logspot-io/openapi/logspot-io-events-api-openapi.yml
- filename: logspot-io-groups-api-openapi.yml
  format: yaml
  label: Leapio Groups API
  slug: logspot-io-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logspot-io/openapi/logspot-io-groups-api-openapi.yml
- filename: logspot-io-identities-api-openapi.yml
  format: yaml
  label: Leapio Identities API
  slug: logspot-io-identities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logspot-io/openapi/logspot-io-identities-api-openapi.yml
- filename: logspot-io-identity-api-openapi.yml
  format: yaml
  label: Leapio Identity API
  slug: logspot-io-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logspot-io/openapi/logspot-io-identity-api-openapi.yml
- filename: logspot-io-organization-api-openapi.yml
  format: yaml
  label: Leapio Organization API
  slug: logspot-io-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logspot-io/openapi/logspot-io-organization-api-openapi.yml
- filename: logspot-io-privacy-requests-api-openapi.yml
  format: yaml
  label: Leapio Privacy Requests API
  slug: logspot-io-privacy-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logspot-io/openapi/logspot-io-privacy-requests-api-openapi.yml
- filename: logspot-io-revenue-api-openapi.yml
  format: yaml
  label: Leapio Revenue API
  slug: logspot-io-revenue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logspot-io/openapi/logspot-io-revenue-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Leapio Authentication
name_suffix: Authentication
oauth_flows:
- clientCredentials
overview: Leapio secures its APIs with apiKey, http, and oauth2 across 4 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the clientCredentials flow(s).
provider_name: Leapio
provider_slug: logspot-io
scheme_count: 4
schemes:
- description: Project public key (prefixed `pk_`). Safe to expose in client-side code.
  in: header
  name: leapioPublicKey
  parameter: x-leapio-pk
  sources:
  - openapi/logspot-io-openapi.yml
  type: apiKey
- description: 'Organization OAuth client for machine-to-machine access. Exchange the client id and secret for a short-lived access token with `client_credentials`, passing `resource=<server>/v1`, then send it as `Authorization: Bearer`. Scopes are limited to the client ceiling set when it was created.'
  flows:
  - flow: clientCredentials
    scopes: 15
    tokenUrl: https://api.leapio.com/api/auth/oauth2/token
  name: oauthClient
  sources:
  - openapi/logspot-io-openapi.yml
  type: oauth2
- description: 'Organization API Token (prefixed `sk_`) sent as `Authorization: Bearer sk_...`. Create one in Settings and grant it scopes. Server-side only.'
  name: apiToken
  scheme: bearer
  sources:
  - openapi/logspot-io-openapi.yml
  type: http
- description: 'Per-project secret key (prefixed `sk_`) in the `x-leapio-sk` header. Server-side only; an API Token via Authorization: Bearer is preferred.'
  in: header
  name: leapioSecretKey
  parameter: x-leapio-sk
  sources:
  - openapi/logspot-io-openapi.yml
  type: apiKey
slug: logspot-io-authentication
source_filename: logspot-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://www.leapio.com/docs/api-authentication\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\n  oauth2_flows:\n  - clientCredentials\nschemes:\n- name: leapioPublicKey\n  type: apiKey\n  in: header\n  parameter: x-leapio-pk\n  description: Project public key (prefixed `pk_`). Safe to expose in client-side code.\n  sources:\n  - openapi/logspot-io-openapi.yml\n- name: oauthClient\n  type: oauth2\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://api.leapio.com/api/auth/oauth2/token\n    scopes: 15\n  description: 'Organization OAuth client for machine-to-machine access. Exchange the client id and secret for a short-lived access token with `client_credentials`, passing `resource=<server>/v1`, then\n    send it as `Authorization: Bearer`. Scopes are limited to the client ceiling set when it was created.'\n  sources:\n  - openapi/logspot-io-openapi.yml\n- name: apiToken\n  type: http\n\
  \  scheme: bearer\n  description: 'Organization API Token (prefixed `sk_`) sent as `Authorization: Bearer sk_...`. Create one in Settings and grant it scopes. Server-side only.'\n  sources:\n  - openapi/logspot-io-openapi.yml\n- name: leapioSecretKey\n  type: apiKey\n  in: header\n  parameter: x-leapio-sk\n  description: 'Per-project secret key (prefixed `sk_`) in the `x-leapio-sk` header. Server-side only; an API Token via Authorization: Bearer is preferred.'\n  sources:\n  - openapi/logspot-io-openapi.yml\ndocs: https://www.leapio.com/docs/api-authentication\nderived_from: openapi/logspot-io-openapi.yml\nnotes:\n- The pk_ / sk_ prefix is part of the key and the API rejects a request without it.\n- 'A legacy project secret can still be sent as x-leapio-sk: sk_... and behaves like a project-scoped API token.'\n- API Access (reads with an API token or OAuth client) requires the Pro or Enterprise plan; ingest scopes work on every plan.\n- The MCP server uses OAuth sign-in as a person rather\
  \ than a machine credential.\n"
source_yaml_url: https://artifacts.apis.io/logspot-io/authentication/logspot-io-authentication.yml
summary_line: apiKey/http/oauth2 · 4 schemes
tags:
- Company
- Analytics
- Product Analytics
- Go-To-Market
- Identity Resolution
- Revenue Attribution
- MCP
- Consent
---
