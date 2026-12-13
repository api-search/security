---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sagaris-activities-api-openapi.yml
  format: yaml
  label: SAGARIS Activities API
  slug: sagaris-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sagaris/openapi/sagaris-activities-api-openapi.yml
- filename: sagaris-calls-api-openapi.yml
  format: yaml
  label: SAGARIS Calls API
  slug: sagaris-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sagaris/openapi/sagaris-calls-api-openapi.yml
- filename: sagaris-contacts-api-openapi.yml
  format: yaml
  label: SAGARIS Contacts API
  slug: sagaris-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sagaris/openapi/sagaris-contacts-api-openapi.yml
- filename: sagaris-deals-api-openapi.yml
  format: yaml
  label: SAGARIS Deals API
  slug: sagaris-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sagaris/openapi/sagaris-deals-api-openapi.yml
- filename: sagaris-sequences-api-openapi.yml
  format: yaml
  label: SAGARIS Sequences API
  slug: sagaris-sequences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sagaris/openapi/sagaris-sequences-api-openapi.yml
- filename: sagaris-social-checklist-api-openapi.yml
  format: yaml
  label: SAGARIS Social checklist API
  slug: sagaris-social-checklist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sagaris/openapi/sagaris-social-checklist-api-openapi.yml
- filename: sagaris-suppression-api-openapi.yml
  format: yaml
  label: SAGARIS Suppression API
  slug: sagaris-suppression-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sagaris/openapi/sagaris-suppression-api-openapi.yml
- filename: sagaris-linked-in-api-openapi.yml
  format: yaml
  label: SAGARIS Linked In API
  slug: sagaris-linked-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sagaris/openapi/sagaris-linked-in-api-openapi.yml
auth_types: []
description: Authentication uses workspace API keys presented as Bearer tokens in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SAGARIS Authentication
name_suffix: Authentication
oauth_flows: []
overview: SAGARIS declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SAGARIS
provider_slug: sagaris
scheme_count: 1
schemes:
- evidence: Send it as a bearer token. The scheme name is matched case‑insensitively; nothing else is accepted.
  header: Authorization
  how_to_obtain: API keys are minted in Settings > API keys (admin action) or via an MCP client OAuth sign‑in; the plaintext key is returned once at creation.
  location: header
  name: Bearer
  type: http-bearer
slug: sagaris-authentication
source_filename: sagaris-authentication.yml
source_heading: Authentication Profile
source_url: https://www.sagaris.ai/docs/authentication
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.sagaris.ai/docs/authentication\nsources:\n- https://www.sagaris.ai/docs/authentication\n- https://www.sagaris.ai/docs/rest-api\n- https://www.sagaris.ai/docs/webhooks\n- https://www.sagaris.ai/docs/quickstart\ndescription: Authentication uses workspace API keys presented as Bearer tokens in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Send it as a bearer token. The scheme name is matched case‑insensitively; nothing else is accepted.\n  location: header\n  header: Authorization\n  how_to_obtain: API keys are minted in Settings > API keys (admin action) or via an MCP client OAuth sign‑in; the plaintext key is returned once\n    at creation.\nnote: No OAuth2, apiKey, or other authentication schemes are documented.\ndocs: https://www.sagaris.ai/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/sagaris/authentication/sagaris-authentication.yml
summary_line: 1 scheme
tags:
- CRM
- Sales
- Revenue Operations
- MCP
- AI Agents
---
