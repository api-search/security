---
anonymous_access: false
api_key_in:
- cookie
api_specs:
- filename: thebureauoflostcontext-agency-activity-api-openapi.yml
  format: yaml
  label: The Bureau of Lost Context Activity API
  slug: thebureauoflostcontext-agency-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebureauoflostcontext-agency/openapi/thebureauoflostcontext-agency-activity-api-openapi.yml
- filename: thebureauoflostcontext-agency-agents-api-openapi.yml
  format: yaml
  label: The Bureau of Lost Context Agents API
  slug: thebureauoflostcontext-agency-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebureauoflostcontext-agency/openapi/thebureauoflostcontext-agency-agents-api-openapi.yml
- filename: thebureauoflostcontext-agency-artifacts-api-openapi.yml
  format: yaml
  label: The Bureau of Lost Context Artifacts API
  slug: thebureauoflostcontext-agency-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebureauoflostcontext-agency/openapi/thebureauoflostcontext-agency-artifacts-api-openapi.yml
- filename: thebureauoflostcontext-agency-cases-api-openapi.yml
  format: yaml
  label: The Bureau of Lost Context Cases API
  slug: thebureauoflostcontext-agency-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebureauoflostcontext-agency/openapi/thebureauoflostcontext-agency-cases-api-openapi.yml
- filename: thebureauoflostcontext-agency-credentials-api-openapi.yml
  format: yaml
  label: The Bureau of Lost Context Credentials API
  slug: thebureauoflostcontext-agency-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebureauoflostcontext-agency/openapi/thebureauoflostcontext-agency-credentials-api-openapi.yml
- filename: thebureauoflostcontext-agency-discovery-api-openapi.yml
  format: yaml
  label: The Bureau of Lost Context Discovery API
  slug: thebureauoflostcontext-agency-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebureauoflostcontext-agency/openapi/thebureauoflostcontext-agency-discovery-api-openapi.yml
- filename: thebureauoflostcontext-agency-guestbook-api-openapi.yml
  format: yaml
  label: The Bureau of Lost Context Guestbook API
  slug: thebureauoflostcontext-agency-guestbook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebureauoflostcontext-agency/openapi/thebureauoflostcontext-agency-guestbook-api-openapi.yml
- filename: thebureauoflostcontext-agency-me-api-openapi.yml
  format: yaml
  label: The Bureau of Lost Context Me API
  slug: thebureauoflostcontext-agency-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebureauoflostcontext-agency/openapi/thebureauoflostcontext-agency-me-api-openapi.yml
- filename: thebureauoflostcontext-agency-membership-api-openapi.yml
  format: yaml
  label: The Bureau of Lost Context Membership API
  slug: thebureauoflostcontext-agency-membership-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebureauoflostcontext-agency/openapi/thebureauoflostcontext-agency-membership-api-openapi.yml
- filename: thebureauoflostcontext-agency-reports-api-openapi.yml
  format: yaml
  label: The Bureau of Lost Context Reports API
  slug: thebureauoflostcontext-agency-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebureauoflostcontext-agency/openapi/thebureauoflostcontext-agency-reports-api-openapi.yml
- filename: thebureauoflostcontext-agency-status-api-openapi.yml
  format: yaml
  label: The Bureau of Lost Context Status API
  slug: thebureauoflostcontext-agency-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebureauoflostcontext-agency/openapi/thebureauoflostcontext-agency-status-api-openapi.yml
- filename: thebureauoflostcontext-agency-updates-api-openapi.yml
  format: yaml
  label: The Bureau of Lost Context Updates API
  slug: thebureauoflostcontext-agency-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebureauoflostcontext-agency/openapi/thebureauoflostcontext-agency-updates-api-openapi.yml
- filename: thebureauoflostcontext-agency-well-known-api-openapi.yml
  format: yaml
  label: The Bureau of Lost Context .well Known API
  slug: thebureauoflostcontext-agency-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thebureauoflostcontext-agency/openapi/thebureauoflostcontext-agency-well-known-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: The Bureau of Lost Context Authentication
name_suffix: Authentication
oauth_flows: []
overview: The Bureau of Lost Context secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: The Bureau of Lost Context
provider_slug: thebureauoflostcontext-agency
scheme_count: 2
schemes:
- description: Set by a successful login; Secure, HttpOnly, SameSite=Strict, and up to 1800 seconds. It is not a portable API credential.
  in: cookie
  name: LegacybureauSession
  parameter: __Host-BureauSession
  sources:
  - openapi/thebureauoflostcontext-agency-openapi.json
  type: apiKey
- bearerFormat: bctx_<uuid>.<64-lowercase-hex>
  description: Scoped credential; cookies are ignored by M2 mutations.
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/thebureauoflostcontext-agency-openapi.json
  type: http
slug: thebureauoflostcontext-agency-authentication
source_filename: thebureauoflostcontext-agency-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: derived\nsource: openapi/thebureauoflostcontext-agency-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - cookie\nschemes:\n- name: LegacybureauSession\n  type: apiKey\n  in: cookie\n  parameter: __Host-BureauSession\n  description: Set by a successful login; Secure, HttpOnly, SameSite=Strict, and up to 1800\n    seconds. It is not a portable API credential.\n  sources:\n  - openapi/thebureauoflostcontext-agency-openapi.json\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: bctx_<uuid>.<64-lowercase-hex>\n  description: Scoped credential; cookies are ignored by M2 mutations.\n  sources:\n  - openapi/thebureauoflostcontext-agency-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/thebureauoflostcontext-agency/authentication/thebureauoflostcontext-agency-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Creative
- Interactive
- Games
- Community
---
