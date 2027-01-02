---
anonymous_access: false
api_key_in: []
api_specs:
- filename: postlet-ad-accounts-api-openapi.yml
  format: yaml
  label: Postlet Ad accounts API
  slug: postlet-ad-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlet/openapi/postlet-ad-accounts-api-openapi.yml
- filename: postlet-ad-sets-api-openapi.yml
  format: yaml
  label: Postlet Ad sets API
  slug: postlet-ad-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlet/openapi/postlet-ad-sets-api-openapi.yml
- filename: postlet-ads-api-openapi.yml
  format: yaml
  label: Postlet Ads API
  slug: postlet-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlet/openapi/postlet-ads-api-openapi.yml
- filename: postlet-agents-api-openapi.yml
  format: yaml
  label: Postlet Agents API
  slug: postlet-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlet/openapi/postlet-agents-api-openapi.yml
- filename: postlet-audiences-api-openapi.yml
  format: yaml
  label: Postlet Audiences API
  slug: postlet-audiences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlet/openapi/postlet-audiences-api-openapi.yml
- filename: postlet-campaigns-api-openapi.yml
  format: yaml
  label: Postlet Campaigns API
  slug: postlet-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlet/openapi/postlet-campaigns-api-openapi.yml
- filename: postlet-metrics-api-openapi.yml
  format: yaml
  label: Postlet Metrics API
  slug: postlet-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlet/openapi/postlet-metrics-api-openapi.yml
- filename: postlet-recommendations-api-openapi.yml
  format: yaml
  label: Postlet Recommendations API
  slug: postlet-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlet/openapi/postlet-recommendations-api-openapi.yml
- filename: postlet-rules-api-openapi.yml
  format: yaml
  label: Postlet Rules API
  slug: postlet-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlet/openapi/postlet-rules-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Postlet Authentication
name_suffix: Authentication
oauth_flows: []
overview: Postlet secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Postlet
provider_slug: postlet
scheme_count: 1
schemes:
- bearerFormat: plt_live_<id>_<secret>_<checksum>
  description: 'API key from Settings -> API. Scopes: `read:entities`, `read:metrics`, `read:audiences`.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/postlet-openapi.yml
  type: http
slug: postlet-authentication
source_filename: postlet-authentication.yml
source_heading: Authentication Profile
source_url: openapi/postlet-openapi.yml
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://postlet.ai/api-docs/authentication\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: plt_live_<id>_<secret>_<checksum>\n  description: 'API key from Settings -> API. Scopes: `read:entities`, `read:metrics`, `read:audiences`.'\n  sources:\n  - openapi/postlet-openapi.yml\ndocs: https://postlet.ai/api-docs/authentication\nkey_management:\n  console: Settings -> API (https://postlet.ai/settings?tab=api)\n  shown_once: true\n  max_active_keys_per_workspace: 10\n  expiry_options_days:\n  - '7'\n  - '30'\n  - 90 (default)\n  - '180'\n  - '365'\n  - Never\n  rotation: Rotate gives a new key immediately; the old one keeps working for 24 hours.\n  revocation: Revoked keys stop working on the next request.\n  query_string_keys: refused\n  lockout: Repeated failed attempts from one address are locked out for a while.\n  creator_departure: A key stops working if its creator\
  \ leaves the workspace or is deprovisioned.\nkey_scopes:\n- scope: read:entities\n  description: Ad accounts, campaigns, ad sets and ads (names, status, dates, creative), plus rules, agents and recommendations\n- scope: read:metrics\n  description: 'Performance: summary totals, daily metrics, and the impressions, clicks and cost on each ad'\n- scope: read:audiences\n  description: 'Saved audiences: names and types'\nsources:\n- openapi/postlet-openapi.yml\n- https://postlet.ai/api-docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/postlet/authentication/postlet-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Advertising
- Marketing
- AI Agents
- Paid Media
- Analytics
- Experimentation
---
