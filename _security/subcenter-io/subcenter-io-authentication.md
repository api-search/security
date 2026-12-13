---
anonymous_access: false
api_key_in: []
api_specs:
- filename: subcenter-io-activity-api-openapi.yml
  format: yaml
  label: SubCenter.io Activity API
  slug: subcenter-io-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subcenter-io/openapi/subcenter-io-activity-api-openapi.yml
- filename: subcenter-io-clients-api-openapi.yml
  format: yaml
  label: SubCenter.io Clients API
  slug: subcenter-io-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subcenter-io/openapi/subcenter-io-clients-api-openapi.yml
- filename: subcenter-io-exports-api-openapi.yml
  format: yaml
  label: SubCenter.io Exports API
  slug: subcenter-io-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subcenter-io/openapi/subcenter-io-exports-api-openapi.yml
- filename: subcenter-io-invoices-api-openapi.yml
  format: yaml
  label: SubCenter.io Invoices API
  slug: subcenter-io-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subcenter-io/openapi/subcenter-io-invoices-api-openapi.yml
- filename: subcenter-io-people-api-openapi.yml
  format: yaml
  label: SubCenter.io People API
  slug: subcenter-io-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subcenter-io/openapi/subcenter-io-people-api-openapi.yml
- filename: subcenter-io-seats-api-openapi.yml
  format: yaml
  label: SubCenter.io Seats API
  slug: subcenter-io-seats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subcenter-io/openapi/subcenter-io-seats-api-openapi.yml
- filename: subcenter-io-tools-api-openapi.yml
  format: yaml
  label: SubCenter.io Tools API
  slug: subcenter-io-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subcenter-io/openapi/subcenter-io-tools-api-openapi.yml
- filename: subcenter-io-webhooks-api-openapi.yml
  format: yaml
  label: SubCenter.io Webhooks API
  slug: subcenter-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subcenter-io/openapi/subcenter-io-webhooks-api-openapi.yml
- filename: subcenter-io-workspace-api-openapi.yml
  format: yaml
  label: SubCenter.io Workspace API
  slug: subcenter-io-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subcenter-io/openapi/subcenter-io-workspace-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: SubCenter.io Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: SubCenter.io secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: SubCenter.io
provider_slug: subcenter-io
scheme_count: 2
schemes:
- description: A workspace API key (sck_…) from Settings → Agents & API.
  name: apiKey
  scheme: bearer
  sources:
  - openapi/subcenter-io-openapi.json
  type: http
- description: Authorization code with PKCE (S256). Clients can register themselves at /oauth/register.
  flows:
  - authorizationUrl: https://subcenter.io/oauth/authorize
    flow: authorizationCode
    scopes: 7
    tokenUrl: https://subcenter.io/oauth/token
  name: oauth2
  sources:
  - openapi/subcenter-io-openapi.json
  type: oauth2
slug: subcenter-io-authentication
source_filename: subcenter-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: derived\nsource: openapi/subcenter-io-openapi.json\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: A workspace API key (sck_…) from Settings → Agents & API.\n  sources:\n  - openapi/subcenter-io-openapi.json\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://subcenter.io/oauth/authorize\n    tokenUrl: https://subcenter.io/oauth/token\n    scopes: 7\n  description: Authorization code with PKCE (S256). Clients can register themselves at /oauth/register.\n  sources:\n  - openapi/subcenter-io-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/subcenter-io/authentication/subcenter-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Team Expense Tracking
- Privacy
---
