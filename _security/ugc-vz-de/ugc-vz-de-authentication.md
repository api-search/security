---
anonymous_access: true
api_key_in: []
api_specs:
- filename: ugc-vz-de-creators-api-openapi.yml
  format: yaml
  label: UGC VZ Creators API
  slug: ugc-vz-de-creators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ugc-vz-de/openapi/ugc-vz-de-creators-api-openapi.yml
- filename: ugc-vz-de-meta-api-openapi.yml
  format: yaml
  label: UGC VZ Meta API
  slug: ugc-vz-de-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ugc-vz-de/openapi/ugc-vz-de-meta-api-openapi.yml
- filename: ugc-vz-de-outreach-api-openapi.yml
  format: yaml
  label: UGC VZ Outreach API
  slug: ugc-vz-de-outreach-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ugc-vz-de/openapi/ugc-vz-de-outreach-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: UGC VZ Authentication
name_suffix: Authentication
oauth_flows: []
overview: UGC VZ declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: UGC VZ
provider_slug: ugc-vz-de
scheme_count: 3
schemes:
- description: Public read‑only access, no authentication required for discovery endpoints.
  type: none
- algorithm: ed25519
  description: RFC 9421 HTTP Message Signatures with ed25519, using `Signature-Agent`, `Signature-Input`, `Signature` headers.
  header: Signature-Agent
  name: Web Bot Auth
  tag: web-bot-auth
  type: httpSignature
- cookie_name: session
  description: Human‑authenticated browser sessions via passwordless email OTP or magic link; cookie is HttpOnly; Secure; SameSite=Lax.
  name: Session Cookie
  type: cookie
slug: ugc-vz-de-authentication
source_filename: ugc-vz-de-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: searched\nsource: https://ugc-vz.de/auth.md\nschemes:\n  - type: none\n    description: Public read‑only access, no authentication required for discovery endpoints.\n  - type: httpSignature\n    name: Web Bot Auth\n    description: RFC 9421 HTTP Message Signatures with ed25519, using `Signature-Agent`, `Signature-Input`, `Signature` headers.\n    header: Signature-Agent\n    algorithm: ed25519\n    tag: web-bot-auth\n  - type: cookie\n    name: Session Cookie\n    description: Human‑authenticated browser sessions via passwordless email OTP or magic link; cookie is HttpOnly; Secure; SameSite=Lax.\n    cookie_name: session\n"
source_yaml_url: https://artifacts.apis.io/ugc-vz-de/authentication/ugc-vz-de-authentication.yml
summary_line: 3 schemes
tags:
- Company
- UGC
- Video Marketing
- Creator Economy
- DACH
---
