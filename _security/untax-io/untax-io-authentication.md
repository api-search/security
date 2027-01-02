---
anonymous_access: false
api_key_in: []
api_specs:
- filename: untax-io-audits-api-openapi.yml
  format: yaml
  label: Untax Audits API
  slug: untax-io-audits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untax-io/openapi/untax-io-audits-api-openapi.yml
- filename: untax-io-escrow-api-openapi.yml
  format: yaml
  label: Untax Escrow API
  slug: untax-io-escrow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untax-io/openapi/untax-io-escrow-api-openapi.yml
- filename: untax-io-evidence-api-openapi.yml
  format: yaml
  label: Untax Evidence API
  slug: untax-io-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untax-io/openapi/untax-io-evidence-api-openapi.yml
- filename: untax-io-mcp-api-openapi.yml
  format: yaml
  label: Untax MCP API
  slug: untax-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untax-io/openapi/untax-io-mcp-api-openapi.yml
- filename: untax-io-microtransactions-api-openapi.yml
  format: yaml
  label: Untax Microtransactions API
  slug: untax-io-microtransactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untax-io/openapi/untax-io-microtransactions-api-openapi.yml
- filename: untax-io-oauth-api-openapi.yml
  format: yaml
  label: Untax OAuth API
  slug: untax-io-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untax-io/openapi/untax-io-oauth-api-openapi.yml
- filename: untax-io-pay-api-openapi.yml
  format: yaml
  label: Untax Pay API
  slug: untax-io-pay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untax-io/openapi/untax-io-pay-api-openapi.yml
- filename: untax-io-properties-api-openapi.yml
  format: yaml
  label: Untax Properties API
  slug: untax-io-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untax-io/openapi/untax-io-properties-api-openapi.yml
- filename: untax-io-veteran-api-openapi.yml
  format: yaml
  label: Untax Veteran API
  slug: untax-io-veteran-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untax-io/openapi/untax-io-veteran-api-openapi.yml
- filename: untax-io-webhooks-api-openapi.yml
  format: yaml
  label: Untax Webhooks API
  slug: untax-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untax-io/openapi/untax-io-webhooks-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Untax Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Untax secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Untax
provider_slug: untax-io
scheme_count: 2
schemes:
- description: A product-specific signed access token bound to a live account grant, audience and permissions.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/untax-io-openapi.yml
  type: http
- description: Explicit account consent with an exact product audience and supported permissions.
  flows:
  - authorizationUrl: https://untax.io/oauth/authorize
    flow: authorizationCode
    scopes: 3
    tokenUrl: https://untax.io/oauth/token
  name: oauth2
  sources:
  - openapi/untax-io-openapi.yml
  type: oauth2
slug: untax-io-authentication
source_filename: untax-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource: openapi/untax-io-openapi.yml\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: A product-specific signed access token bound to a live account grant, audience\n    and permissions.\n  sources:\n  - openapi/untax-io-openapi.yml\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://untax.io/oauth/authorize\n    tokenUrl: https://untax.io/oauth/token\n    scopes: 3\n  description: Explicit account consent with an exact product audience and supported permissions.\n  sources:\n  - openapi/untax-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/untax-io/authentication/untax-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Property Tax
- Veteran Owned
- Real Estate
- Financial Tech
---
