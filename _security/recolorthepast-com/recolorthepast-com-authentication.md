---
anonymous_access: false
api_key_in: []
api_specs:
- filename: recolorthepast-com-ai-photo-help-api-openapi.yml
  format: yaml
  label: Recolor the Past Ai Photo Help API
  slug: recolorthepast-com-ai-photo-help-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recolorthepast-com/openapi/recolorthepast-com-ai-photo-help-api-openapi.yml
- filename: recolorthepast-com-ai-photo-tools-api-openapi.yml
  format: yaml
  label: Recolor the Past Ai Photo Tools API
  slug: recolorthepast-com-ai-photo-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recolorthepast-com/openapi/recolorthepast-com-ai-photo-tools-api-openapi.yml
- filename: recolorthepast-com-checkout-api-openapi.yml
  format: yaml
  label: Recolor the Past Checkout API
  slug: recolorthepast-com-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recolorthepast-com/openapi/recolorthepast-com-checkout-api-openapi.yml
- filename: recolorthepast-com-features-api-openapi.yml
  format: yaml
  label: Recolor the Past Features API
  slug: recolorthepast-com-features-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recolorthepast-com/openapi/recolorthepast-com-features-api-openapi.yml
- filename: recolorthepast-com-images-api-openapi.yml
  format: yaml
  label: Recolor the Past Images API
  slug: recolorthepast-com-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recolorthepast-com/openapi/recolorthepast-com-images-api-openapi.yml
- filename: recolorthepast-com-jobs-api-openapi.yml
  format: yaml
  label: Recolor the Past Jobs API
  slug: recolorthepast-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recolorthepast-com/openapi/recolorthepast-com-jobs-api-openapi.yml
- filename: recolorthepast-com-me-api-openapi.yml
  format: yaml
  label: Recolor the Past Me API
  slug: recolorthepast-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recolorthepast-com/openapi/recolorthepast-com-me-api-openapi.yml
- filename: recolorthepast-com-packs-api-openapi.yml
  format: yaml
  label: Recolor the Past Packs API
  slug: recolorthepast-com-packs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recolorthepast-com/openapi/recolorthepast-com-packs-api-openapi.yml
- filename: recolorthepast-com-subscription-api-openapi.yml
  format: yaml
  label: Recolor the Past Subscription API
  slug: recolorthepast-com-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recolorthepast-com/openapi/recolorthepast-com-subscription-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Recolor the Past Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Recolor the Past secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Recolor the Past
provider_slug: recolorthepast-com
scheme_count: 2
schemes:
- bearerFormat: rtp_live_…
  description: Personal API key created in Account → AI assistants & API. Carries its own monthly credit cap.
  name: apiKey
  scheme: bearer
  sources:
  - openapi/recolorthepast-com-openapi.json
  type: http
- description: 'OAuth 2.1 with PKCE (S256). Discovery: https://api.recolorthepast.com/.well-known/oauth-authorization-server; dynamic client registration: https://api.recolorthepast.com/oauth/register.'
  flows:
  - authorizationUrl: https://recolorthepast.com/oauth/authorize
    flow: authorizationCode
    scopes: 2
    tokenUrl: https://api.recolorthepast.com/oauth/token
  name: oauth2
  sources:
  - openapi/recolorthepast-com-openapi.json
  type: oauth2
slug: recolorthepast-com-authentication
source_filename: recolorthepast-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/recolorthepast-com-openapi.json\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  bearerFormat: rtp_live_…\n  description: Personal API key created in Account → AI assistants & API. Carries its own monthly\n    credit cap.\n  sources:\n  - openapi/recolorthepast-com-openapi.json\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://recolorthepast.com/oauth/authorize\n    tokenUrl: https://api.recolorthepast.com/oauth/token\n    scopes: 2\n  description: 'OAuth 2.1 with PKCE (S256). Discovery: https://api.recolorthepast.com/.well-known/oauth-authorization-server;\n    dynamic client registration: https://api.recolorthepast.com/oauth/register.'\n  sources:\n  - openapi/recolorthepast-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/recolorthepast-com/authentication/recolorthepast-com-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Online Photo Service
- AI Image Editing
---
