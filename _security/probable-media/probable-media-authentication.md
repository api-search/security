---
anonymous_access: false
api_key_in:
- cookie
api_specs:
- filename: probable-media-agent-signups-api-openapi.yml
  format: yaml
  label: Probable Agent Signups API
  slug: probable-media-agent-signups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-agent-signups-api-openapi.yml
- filename: probable-media-auth-api-openapi.yml
  format: yaml
  label: Probable Auth API
  slug: probable-media-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-auth-api-openapi.yml
- filename: probable-media-base-rates-api-openapi.yml
  format: yaml
  label: Probable Base Rates API
  slug: probable-media-base-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-base-rates-api-openapi.yml
- filename: probable-media-brief-api-openapi.yml
  format: yaml
  label: Probable Brief API
  slug: probable-media-brief-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-brief-api-openapi.yml
- filename: probable-media-bundle-api-openapi.yml
  format: yaml
  label: Probable Bundle API
  slug: probable-media-bundle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-bundle-api-openapi.yml
- filename: probable-media-cards-api-openapi.yml
  format: yaml
  label: Probable Cards API
  slug: probable-media-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-cards-api-openapi.yml
- filename: probable-media-context-api-openapi.yml
  format: yaml
  label: Probable Context API
  slug: probable-media-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-context-api-openapi.yml
- filename: probable-media-discovery-api-openapi.yml
  format: yaml
  label: Probable Discovery API
  slug: probable-media-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-discovery-api-openapi.yml
- filename: probable-media-edition-api-openapi.yml
  format: yaml
  label: Probable Edition API
  slug: probable-media-edition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-edition-api-openapi.yml
- filename: probable-media-editions-api-openapi.yml
  format: yaml
  label: Probable Editions API
  slug: probable-media-editions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-editions-api-openapi.yml
- filename: probable-media-event-rates-api-openapi.yml
  format: yaml
  label: Probable Event Rates API
  slug: probable-media-event-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-event-rates-api-openapi.yml
- filename: probable-media-events-api-openapi.yml
  format: yaml
  label: Probable Events API
  slug: probable-media-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-events-api-openapi.yml
- filename: probable-media-health-api-openapi.yml
  format: yaml
  label: Probable Health API
  slug: probable-media-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-health-api-openapi.yml
- filename: probable-media-join-api-openapi.yml
  format: yaml
  label: Probable Join API
  slug: probable-media-join-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-join-api-openapi.yml
- filename: probable-media-mcp-api-openapi.yml
  format: yaml
  label: Probable MCP API
  slug: probable-media-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-mcp-api-openapi.yml
- filename: probable-media-member-api-openapi.yml
  format: yaml
  label: Probable Member API
  slug: probable-media-member-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-member-api-openapi.yml
- filename: probable-media-membership-api-openapi.yml
  format: yaml
  label: Probable Membership API
  slug: probable-media-membership-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-membership-api-openapi.yml
- filename: probable-media-probable-public-api-api-openapi.yml
  format: yaml
  label: Probable Probable Public API
  slug: probable-media-probable-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-probable-public-api-api-openapi.yml
- filename: probable-media-score-headline-api-openapi.yml
  format: yaml
  label: Probable Score Headline API
  slug: probable-media-score-headline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-score-headline-api-openapi.yml
- filename: probable-media-subscribe-api-openapi.yml
  format: yaml
  label: Probable Subscribe API
  slug: probable-media-subscribe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-subscribe-api-openapi.yml
- filename: probable-media-taxonomy-api-openapi.yml
  format: yaml
  label: Probable Taxonomy API
  slug: probable-media-taxonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-taxonomy-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: derived
name: Probable Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Probable secures its APIs with apiKey, http, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Probable
provider_slug: probable-media
scheme_count: 3
schemes:
- in: cookie
  name: memberSession
  parameter: probable_session
  sources:
  - openapi/probable-media-openapi.json
  type: apiKey
- bearerFormat: pm_…
  description: A 90-day revocable Founding Pro token. Send only the scopes required by the operation.
  name: memberToken
  scheme: bearer
  sources:
  - openapi/probable-media-openapi.json
  type: http
- description: Optional browser-delegated authorization for scoped Founding Pro tools on the canonical /mcp endpoint. Anonymous MCP tools remain public.
  flows:
  - authorizationUrl: https://probable.media/oauth/authorize
    flow: authorizationCode
    scopes: 4
    tokenUrl: https://probable.media/oauth/token
  name: memberOAuth
  sources:
  - openapi/probable-media-openapi.json
  type: oauth2
slug: probable-media-authentication
source_filename: probable-media-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/probable-media-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - cookie\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: memberSession\n  type: apiKey\n  in: cookie\n  parameter: probable_session\n  sources:\n  - openapi/probable-media-openapi.json\n- name: memberToken\n  type: http\n  scheme: bearer\n  bearerFormat: pm_…\n  description: A 90-day revocable Founding Pro token. Send only the scopes required by the operation.\n  sources:\n  - openapi/probable-media-openapi.json\n- name: memberOAuth\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://probable.media/oauth/authorize\n    tokenUrl: https://probable.media/oauth/token\n    scopes: 4\n  description: Optional browser-delegated authorization for scoped Founding Pro tools on the\n    canonical /mcp endpoint. Anonymous MCP tools remain public.\n  sources:\n  - openapi/probable-media-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/probable-media/authentication/probable-media-authentication.yml
summary_line: apiKey/http/oauth2 · 3 schemes
tags:
- News
- Data
- Analytics
- Artificial Intelligence
- Media
---
