---
anonymous_access: false
api_key_in: []
api_specs:
- filename: x402layer-cc-openapi-generated.yml
  format: yaml
  label: Singularity Layer API
  slug: x402layer-cc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402layer-cc/openapi/_ae-authored/x402layer-cc-openapi-generated.yml
auth_types: []
description: Authentication methods as described on the Singularity Layer documentation pages.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Singularity Layer Authentication
name_suffix: Authentication
oauth_flows: []
overview: Singularity Layer declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Singularity Layer
provider_slug: x402layer-cc
scheme_count: 2
schemes:
- evidence: Sign one message to get a short-lived session token, reused for every request that session.
  header: Authorization
  location: header
  name: Authorization
  type: http-bearer
- evidence: Create a scoped `X-API-Key` for programmatic access.
  header: X-API-Key
  location: header
  name: X-API-Key
  type: apiKey
slug: x402layer-cc-authentication
source_filename: x402layer-cc-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.x402layer.cc/cloud/concepts/wallet-auth.md
source_yaml: "generated: '2026-11-29'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.x402layer.cc/cloud/concepts/wallet-auth.md\nsources:\n- https://docs.x402layer.cc/cloud/concepts/wallet-auth.md\n- https://docs.x402layer.cc/api-reference/compute-api-keys-list.md\n- https://docs.x402layer.cc/api-reference/compute-api-keys-create.md\n- https://docs.x402layer.cc/api-reference/compute-api-keys-delete.md\ndescription: Authentication methods as described on the Singularity Layer documentation pages.\nschemes:\n- type: http-bearer\n  name: Authorization\n  evidence: Sign one message to get a short-lived session token, reused for every request that session.\n  location: header\n  header: Authorization\n- type: apiKey\n  name: X-API-Key\n  evidence: Create a scoped `X-API-Key` for programmatic access.\n  location: header\n  header: X-API-Key\ndocs: https://docs.x402layer.cc/cloud/concepts/wallet-auth.md\n"
source_yaml_url: https://artifacts.apis.io/x402layer-cc/authentication/x402layer-cc-authentication.yml
summary_line: 2 schemes
tags:
- AI Compute
- Decentralized AI
- Marketplace
- Payments
- Cloud GPU
- No‑code Studio
---
