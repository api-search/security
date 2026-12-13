---
anonymous_access: false
api_key_in: []
auth_types: []
description: Penny Press uses a custom x402 payment‑required protocol for machine clients.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Pennypress Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pennypress declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Pennypress
provider_slug: pennypress-org
scheme_count: 1
schemes:
- evidence: 'Machine clients authorize with money, not identity: the x402 payment-required protocol.'
  how_to_obtain: Pay the stated USDC amount on Base (eip155:8453) to the recipient wallet and retry the request with the payment signature.
  name: x402 payment signature
  type: other
slug: pennypress-org-authentication
source_filename: pennypress-org-authentication.yml
source_heading: Authentication Profile
source_url: https://www.pennypress.org/.well-known/oauth-authorization-server
source_yaml: "generated: '2026-11-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.pennypress.org/.well-known/oauth-authorization-server\nsources:\n- https://www.pennypress.org/.well-known/oauth-authorization-server\n- https://www.pennypress.org/.well-known/oauth-protected-resource\n- https://www.pennypress.org/auth.md\ndescription: Penny Press uses a custom x402 payment‑required protocol for machine clients.\nschemes:\n- type: other\n  name: x402 payment signature\n  evidence: 'Machine clients authorize with money, not identity: the x402 payment-required protocol.'\n  how_to_obtain: Pay the stated USDC amount on Base (eip155:8453) to the recipient wallet and retry the request with the payment signature.\ndocs: https://www.pennypress.org/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/pennypress-org/authentication/pennypress-org-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Essays
- Open Data
- Freedom
- Education
---
