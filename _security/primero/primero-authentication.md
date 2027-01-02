---
anonymous_access: false
api_key_in:
- cookie
api_specs:
- filename: primero-auth-api-openapi.yml
  format: yaml
  label: Primero Auth API
  slug: primero-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/primero/openapi/primero-auth-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Primero Authentication
name_suffix: Authentication
oauth_flows: []
overview: Primero secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Primero
provider_slug: primero
scheme_count: 2
schemes:
- description: Same-origin BFF session cookie set after Keycloak sign-in; browser writes must also send the CSRF value from GET /auth/session in the X-Primia-CSRF header and the tab context in X-Primia-Context.
  in: cookie
  name: productSession
  parameter: __Host-primia-session
  sources:
  - openapi/primero-browser-openapi.yml
  type: apiKey
- description: Agent Studio Connect API (e.g. primero.agents.v1.StudioService/ListProjects) takes an API-audience bearer token with the agent-studio:read role, fresh level-two authentication assurance, and an X-Organization-Id header matching the caller's authorized tenant.
  documented_only: true
  name: studioBearer
  scheme: bearer
  sources:
  - https://docs.primero.com/studio.html
  type: http
slug: primero-authentication
source_filename: primero-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.primero.com/access.html\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - cookie\nschemes:\n- name: productSession\n  type: apiKey\n  in: cookie\n  parameter: __Host-primia-session\n  sources:\n  - openapi/primero-browser-openapi.yml\n  description: Same-origin BFF session cookie set after Keycloak sign-in; browser writes must also send the CSRF value from GET /auth/session in the X-Primia-CSRF header and the tab context in X-Primia-Context.\n- name: studioBearer\n  type: http\n  scheme: bearer\n  documented_only: true\n  description: Agent Studio Connect API (e.g. primero.agents.v1.StudioService/ListProjects) takes an API-audience bearer token with the agent-studio:read role, fresh level-two authentication assurance, and an X-Organization-Id header matching the caller's authorized tenant.\n  sources:\n  - https://docs.primero.com/studio.html\ndocs: https://docs.primero.com/access.html\nidentity_provider:\n \
  \ product: Keycloak\n  note: A sign-in target identifies the Keycloak realm; Keycloak can redirect to the company identity provider (including Google) and request MFA. Provider tokens stay on the server.\n  source: https://docs.primero.com/access.html\ndocs_pages:\n- https://docs.primero.com/access.html\n- https://docs.primero.com/browser-api.html\n- https://docs.primero.com/studio.html\n"
source_yaml_url: https://artifacts.apis.io/primero/authentication/primero-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Company
- Artificial Intelligence
- AI Agents
- Enterprise
- Latin America
- Authentication
- Business Intelligence
- Event
---
