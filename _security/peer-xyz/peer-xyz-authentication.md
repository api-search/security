---
anonymous_access: false
api_key_in: []
api_specs:
- filename: peer-xyz-openapi-generated.yml
  format: yaml
  label: Peer API
  slug: peer-xyz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peer-xyz/openapi/_ae-authored/peer-xyz-openapi-generated.yml
auth_types: []
description: Peer API authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Peer Authentication
name_suffix: Authentication
oauth_flows: []
overview: Peer declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Peer
provider_slug: peer-xyz
scheme_count: 1
schemes:
- evidence: Set getAuthorizationToken for a fresh bearer token per request, or supply authorizationToken for a fixed token.
  header: Authorization
  how_to_obtain: Obtain a bearer token via Peer’s getAuthorizationToken method or use a pre‑generated token supplied as authorizationToken.
  location: header
  name: Bearer Token
  type: http-bearer
slug: peer-xyz-authentication
source_filename: peer-xyz-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.peer.xyz/developer/sdk/client-reference#uploadicloudmailsellercredential
source_yaml: "generated: '2026-11-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.peer.xyz/developer/sdk/client-reference#uploadicloudmailsellercredential\nsources:\n- https://docs.peer.xyz/developer/sdk/client-reference#uploadicloudmailsellercredential\n- https://docs.peer.xyz/guides/for-buyers/complete-guide-to-onboarding\n- https://docs.pay.peer.xyz/cli/setup\n- https://docs.pay.peer.xyz/guides/merchant-setup\ndescription: Peer API authentication\nschemes:\n- type: http-bearer\n  name: Bearer Token\n  evidence: Set getAuthorizationToken for a fresh bearer token per request, or supply authorizationToken for a fixed token.\n  location: header\n  header: Authorization\n  how_to_obtain: Obtain a bearer token via Peer’s getAuthorizationToken method or use a pre‑generated token supplied as authorizationToken.\ndocs: https://docs.peer.xyz/developer/sdk/client-reference#uploadicloudmailsellercredential\n"
source_yaml_url: https://artifacts.apis.io/peer-xyz/authentication/peer-xyz-authentication.yml
summary_line: 1 scheme
tags:
- Cryptocurrency
- Peer-to-Peer
- Payments
- Finance
- Trading
---
