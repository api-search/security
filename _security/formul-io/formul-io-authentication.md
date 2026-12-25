---
anonymous_access: false
api_key_in: []
api_specs:
- filename: formul-io-calculators-api-openapi.yml
  format: yaml
  label: Formul.io Calculators API
  slug: formul-io-calculators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formul-io/openapi/formul-io-calculators-api-openapi.yml
- filename: formul-io-ingredients-api-openapi.yml
  format: yaml
  label: Formul.io Ingredients API
  slug: formul-io-ingredients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formul-io/openapi/formul-io-ingredients-api-openapi.yml
- filename: formul-io-public-api-openapi.yml
  format: yaml
  label: Formul.io Public API
  slug: formul-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formul-io/openapi/formul-io-public-api-openapi.yml
- filename: formul-io-recipes-api-openapi.yml
  format: yaml
  label: Formul.io Recipes API
  slug: formul-io-recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formul-io/openapi/formul-io-recipes-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Formul.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: Formul.io secures its APIs with http and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Formul.io
provider_slug: formul-io
scheme_count: 3
schemes:
- description: API key (fio_...) or OAuth 2.1 access token
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/formul-io-openapi.yml
  type: http
- description: 'Static API key created in Formul.io Settings → Security, sent as Authorization: Bearer fio_YOUR_KEY_HERE; permissions are picked per key and the key is shown only once. Keys can be revoked in Settings → Security.'
  key_prefix: fio_
  name: ApiKey
  scheme: bearer
  sources:
  - https://formul.io/mcp/guide
  type: http
- access_token_ttl_seconds: 900
  description: OAuth 2.1 authorization_code with PKCE S256. Issuer https://api.formul.io; resource https://api.formul.io/mcp must be included in authorize, token and refresh requests. Public clients use the none token authentication method. Dynamic client registration is supported. Access tokens last 15 minutes; each refresh replaces the old pair and starts a new 30-day refresh period; reusing an old rotated refresh token revokes that connection's chain.
  flows:
    authorizationCode:
      authorizationUrl: https://app.formul.io/oauth/authorize
      pkce: S256
      registrationUrl: https://api.formul.io/api/v1/oauth/register
      revocationUrl: https://api.formul.io/api/v1/oauth/revoke
      tokenUrl: https://api.formul.io/api/v1/oauth/token
  metadata: https://api.formul.io/.well-known/oauth-authorization-server
  name: OAuth2
  refresh_token_idle_expiry: 30 days
  sources:
  - https://formul.io/mcp/guide
  - https://formul.io/.well-known/mcp/server-card.json
  type: oauth2
slug: formul-io-authentication
source_filename: formul-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://formul.io/mcp/guide\ndocs: https://formul.io/mcp/guide\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: API key (fio_...) or OAuth 2.1 access token\n  sources:\n  - openapi/formul-io-openapi.yml\n- name: ApiKey\n  type: http\n  scheme: bearer\n  description: \"Static API key created in Formul.io Settings → Security, sent as Authorization: Bearer fio_YOUR_KEY_HERE; permissions are picked per key and the key is shown only once. Keys can be revoked in Settings → Security.\"\n  key_prefix: fio_\n  sources:\n  - https://formul.io/mcp/guide\n- name: OAuth2\n  type: oauth2\n  description: OAuth 2.1 authorization_code with PKCE S256. Issuer https://api.formul.io; resource https://api.formul.io/mcp must be included in authorize, token and refresh requests. Public clients use the none token authentication method. Dynamic client registration is supported. Access\
  \ tokens last 15 minutes; each refresh replaces the old pair and starts a new 30-day refresh period; reusing an old rotated refresh token revokes that connection's chain.\n  flows:\n    authorizationCode:\n      authorizationUrl: https://app.formul.io/oauth/authorize\n      tokenUrl: https://api.formul.io/api/v1/oauth/token\n      registrationUrl: https://api.formul.io/api/v1/oauth/register\n      revocationUrl: https://api.formul.io/api/v1/oauth/revoke\n      pkce: S256\n  metadata: https://api.formul.io/.well-known/oauth-authorization-server\n  access_token_ttl_seconds: 900\n  refresh_token_idle_expiry: 30 days\n  sources:\n  - https://formul.io/mcp/guide\n  - https://formul.io/.well-known/mcp/server-card.json\nnote: The provider-hosted OpenAPI declares only a generic bearer scheme; the OAuth 2.1 and API-key details are read from the MCP reference page and the server card. Endpoints were not called (read from docs only).\n"
source_yaml_url: https://artifacts.apis.io/formul-io/authentication/formul-io-authentication.yml
summary_line: http/oauth2 · 3 schemes
tags:
- Company
- Confectionery
- Food Science
- Recipe Formulation
- Water Activity
- Shelf Life
- MCP
- Food and Beverage
---
