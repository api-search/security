---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: badgebeacon-openapi.yml
  format: yaml
  label: BadgeBeacon Verifiable Credential API
  slug: badgebeacon-verifiable-credential-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/badgebeacon/openapi/badgebeacon-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: BadgeBeacon Authentication
name_suffix: Authentication
oauth_flows: []
overview: BadgeBeacon secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: BadgeBeacon
provider_slug: badgebeacon
scheme_count: 2
schemes:
- description: Organization API key created in Issuer Console > Integrations & Webhooks.
  in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/badgebeacon-openapi.yml
  type: apiKey
- description: JWT session token (or Tenant API Key on /api/mcp).
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/badgebeacon-openapi.yml
  type: http
slug: badgebeacon-authentication
source_filename: badgebeacon-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: derived\nsource: openapi/badgebeacon-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: Organization API key created in Issuer Console > Integrations & Webhooks.\n  sources:\n  - openapi/badgebeacon-openapi.yml\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: JWT session token (or Tenant API Key on /api/mcp).\n  sources:\n  - openapi/badgebeacon-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/badgebeacon/authentication/badgebeacon-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Digital Credentials
- Verifiable Credentials
- Open Badges
- Ed25519
- API Platform
- Software-as-a-Service
---
