---
anonymous_access: false
api_key_in: []
api_specs:
- filename: scenaro-io-openapi-generated.yml
  format: yaml
  label: Scenaro API
  slug: scenaro-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scenaro-io/openapi/_ae-authored/scenaro-io-openapi-generated.yml
auth_types: []
description: Scenaro uses a two‑step authentication flow. First a visitor token (JWT) is obtained via the Identify User endpoint and then used as a Bearer token in the Authorization header for session creation and other API calls. Server‑side calls use an application API key (starts with cf_key_) also sent as a Bearer token.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Scenaro Authentication
name_suffix: Authentication
oauth_flows: []
overview: Scenaro declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Scenaro
provider_slug: scenaro-io
scheme_count: 2
schemes:
- evidence: 'Requires Authorization: Bearer {user_token}.'
  header: Authorization
  how_to_obtain: Call POST /v1/public/token (Identify User) with scenario_uuid and external_id to receive a user_token (JWT).
  location: header
  name: Bearer
  type: http-bearer
- evidence: In Cockpit, open Organization → API Keys and create an application API key. It starts with cf_key_ and is shown once.
  header: Authorization
  how_to_obtain: Create an application API key in Cockpit (starts with cf_key_). Use it as the Bearer token when calling POST /applications/{application_id}/token.
  location: header
  name: Bearer
  type: http-bearer
slug: scenaro-io-authentication
source_filename: scenaro-io-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.scenaro.io/build/authentication/
source_yaml: "generated: '2026-12-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.scenaro.io/build/authentication/\nsources:\n- https://docs.scenaro.io/build/authentication/\n- https://docs.scenaro.io/api-reference/identity/create-visitor-token/\n- https://docs.scenaro.io/introduction/quickstart/\ndescription: Scenaro uses a two‑step authentication flow. First a visitor token (JWT) is obtained via the Identify User endpoint and then used\n  as a Bearer token in the Authorization header for session creation and other API calls. Server‑side calls use an application API key (starts\n  with cf_key_) also sent as a Bearer token.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Requires Authorization: Bearer {user_token}.'\n  location: header\n  header: Authorization\n  how_to_obtain: Call POST /v1/public/token (Identify User) with scenario_uuid and external_id to receive a user_token (JWT).\n- type: http-bearer\n  name: Bearer\n  evidence:\
  \ In Cockpit, open Organization → API Keys and create an application API key. It starts with cf_key_ and is shown once.\n  location: header\n  header: Authorization\n  how_to_obtain: Create an application API key in Cockpit (starts with cf_key_). Use it as the Bearer token when calling POST /applications/{application_id}/token.\ndocs: https://docs.scenaro.io/build/authentication/\n"
source_yaml_url: https://artifacts.apis.io/scenaro-io/authentication/scenaro-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- AI
- E-commerce
- Shopping Assistant
- Voice Interaction
---
