---
anonymous_access: false
api_key_in: []
api_specs:
- filename: neuraldraft-io-blog-api-openapi.yml
  format: yaml
  label: Neural Draft Blog API
  slug: neuraldraft-io-blog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuraldraft-io/openapi/neuraldraft-io-blog-api-openapi.yml
- filename: neuraldraft-io-booking-api-openapi.yml
  format: yaml
  label: Neural Draft Booking API
  slug: neuraldraft-io-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuraldraft-io/openapi/neuraldraft-io-booking-api-openapi.yml
- filename: neuraldraft-io-brand-api-openapi.yml
  format: yaml
  label: Neural Draft Brand API
  slug: neuraldraft-io-brand-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuraldraft-io/openapi/neuraldraft-io-brand-api-openapi.yml
- filename: neuraldraft-io-commerce-api-openapi.yml
  format: yaml
  label: Neural Draft Commerce API
  slug: neuraldraft-io-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuraldraft-io/openapi/neuraldraft-io-commerce-api-openapi.yml
- filename: neuraldraft-io-components-api-openapi.yml
  format: yaml
  label: Neural Draft Components API
  slug: neuraldraft-io-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuraldraft-io/openapi/neuraldraft-io-components-api-openapi.yml
- filename: neuraldraft-io-content-api-openapi.yml
  format: yaml
  label: Neural Draft Content API
  slug: neuraldraft-io-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuraldraft-io/openapi/neuraldraft-io-content-api-openapi.yml
- filename: neuraldraft-io-forms-api-openapi.yml
  format: yaml
  label: Neural Draft Forms API
  slug: neuraldraft-io-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuraldraft-io/openapi/neuraldraft-io-forms-api-openapi.yml
- filename: neuraldraft-io-galleries-api-openapi.yml
  format: yaml
  label: Neural Draft Galleries API
  slug: neuraldraft-io-galleries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuraldraft-io/openapi/neuraldraft-io-galleries-api-openapi.yml
- filename: neuraldraft-io-health-api-openapi.yml
  format: yaml
  label: Neural Draft Health API
  slug: neuraldraft-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuraldraft-io/openapi/neuraldraft-io-health-api-openapi.yml
- filename: neuraldraft-io-images-api-openapi.yml
  format: yaml
  label: Neural Draft Images API
  slug: neuraldraft-io-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuraldraft-io/openapi/neuraldraft-io-images-api-openapi.yml
- filename: neuraldraft-io-jobs-api-openapi.yml
  format: yaml
  label: Neural Draft Jobs API
  slug: neuraldraft-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuraldraft-io/openapi/neuraldraft-io-jobs-api-openapi.yml
- filename: neuraldraft-io-pages-api-openapi.yml
  format: yaml
  label: Neural Draft Pages API
  slug: neuraldraft-io-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuraldraft-io/openapi/neuraldraft-io-pages-api-openapi.yml
- filename: neuraldraft-io-projects-api-openapi.yml
  format: yaml
  label: Neural Draft Projects API
  slug: neuraldraft-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuraldraft-io/openapi/neuraldraft-io-projects-api-openapi.yml
- filename: neuraldraft-io-social-api-openapi.yml
  format: yaml
  label: Neural Draft Social API
  slug: neuraldraft-io-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuraldraft-io/openapi/neuraldraft-io-social-api-openapi.yml
- filename: neuraldraft-io-webhooks-api-openapi.yml
  format: yaml
  label: Neural Draft Webhooks API
  slug: neuraldraft-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuraldraft-io/openapi/neuraldraft-io-webhooks-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Neural Draft Authentication
name_suffix: Authentication
oauth_flows: []
overview: Neural Draft secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Neural Draft
provider_slug: neuraldraft-io
scheme_count: 2
schemes:
- bearerFormat: API Key
  description: 'Project API key. Pass as `Authorization: Bearer ndsk_live_...`. Manage

    keys via [`/projects/me/api-keys`](#tag/Projects). Test-mode keys use

    the `ndsk_test_` prefix.'
  name: apiKeyAuth
  scheme: bearer
  sources:
  - openapi/neuraldraft-io-openapi.yml
  type: http
- description: 'Hosted MCP connector: sign-in with Google or an emailed code (OAuth). No key. Authorization server https://neuraldraft.io, scope mcp.'
  name: hosted-connector-oauth
  sources:
  - https://docs.neuraldraft.io/authentication.md
  - https://neuraldraft.io/.well-known/oauth-protected-resource
  surface: https://neuraldraft.io/mcp
  type: oauth2
slug: neuraldraft-io-authentication
source_filename: neuraldraft-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://docs.neuraldraft.io/authentication.md\n- openapi/neuraldraft-io-openapi.yml\n- https://neuraldraft.io/.well-known/oauth-protected-resource\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: apiKeyAuth\n  type: http\n  scheme: bearer\n  bearerFormat: API Key\n  description: 'Project API key. Pass as `Authorization: Bearer ndsk_live_...`. Manage\n\n    keys via [`/projects/me/api-keys`](#tag/Projects). Test-mode keys use\n\n    the `ndsk_test_` prefix.'\n  sources:\n  - openapi/neuraldraft-io-openapi.yml\n- name: hosted-connector-oauth\n  type: oauth2\n  surface: https://neuraldraft.io/mcp\n  description: 'Hosted MCP connector: sign-in with Google or an emailed code (OAuth). No key. Authorization server https://neuraldraft.io, scope\n    mcp.'\n  sources:\n  - https://docs.neuraldraft.io/authentication.md\n  - https://neuraldraft.io/.well-known/oauth-protected-resource\ndocs: https://docs.neuraldraft.io/authentication\n\
  surfaces:\n- surface: /v1/* REST API, the SDK, @neuraldraft/mcp\n  auth: 'API key (Authorization: Bearer ndsk_live_…)'\n- surface: Hosted connector https://neuraldraft.io/mcp\n  auth: OAuth sign-in (Google or emailed code)\n- surface: nd.js blocks and /_nd/api/* on a site\n  auth: None; public site data only\n- surface: /v1/public/*, POST /v1/contact-forms, /v1/newsletters/subscribe\n  auth: None (tenant from ?project_id=), rate limited per IP\nkey_format:\n  live_prefix: ndsk_live_\n  test_prefix: ndsk_test_\n  storage: hash only; lost keys cannot be recovered\n  management:\n  - listApiKeys\n  - createApiKey\n  - revokeApiKey\nscopes: scopes/neuraldraft-io-scopes.yml\n"
source_yaml_url: https://artifacts.apis.io/neuraldraft-io/authentication/neuraldraft-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Website Hosting
- CMS
- Blogging
- Booking
- E-Commerce
- MCP
- Artificial Intelligence
- Headless CMS
- Webhook
---
