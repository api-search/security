---
anonymous_access: false
api_key_in: []
api_specs:
- filename: freeport-gg-api-openapi.json
  format: json
  label: Freeport Seller API API
  slug: freeport-seller-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freeport-gg/openapi/_original/freeport-gg-api-openapi.json
auth_types: []
description: Authentication methods for Freeport Seller API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Freeport Marketplace Authentication
name_suffix: Authentication
oauth_flows: []
overview: Freeport Marketplace declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Freeport Marketplace
provider_slug: freeport-gg
scheme_count: 2
schemes:
- evidence: 'Prove it: GET /v1/ping with Authorization: Bearer fp_test… .'
  header: Authorization
  how_to_obtain: Mint a key in Selling → Integrations; the key is used as a Bearer token.
  location: header
  name: Bearer
  type: http-bearer
- evidence: 'Send Freeport-Timestamp: t and Freeport-Signature: v1=<hex> beside the bearer header.'
  header: Freeport-Timestamp, Freeport-Signature
  how_to_obtain: Enable signed requests in Selling → Integrations to receive a signing secret (fpsig_…).
  location: header
  name: Freeport signing
  type: hmac
slug: freeport-gg-authentication
source_filename: freeport-gg-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.freeport.gg/guides/signing
source_yaml: "generated: '2026-11-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.freeport.gg/guides/signing\nsources:\n- https://docs.freeport.gg/guides/signing\n- https://docs.freeport.gg/guides/signing\n- https://docs.freeport.gg/guides/getting-started\n- https://docs.freeport.gg/guides/getting-started\ndescription: Authentication methods for Freeport Seller API\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Prove it: GET /v1/ping with Authorization: Bearer fp_test… .'\n  location: header\n  header: Authorization\n  how_to_obtain: Mint a key in Selling → Integrations; the key is used as a Bearer token.\n- type: hmac\n  name: Freeport signing\n  evidence: 'Send Freeport-Timestamp: t and Freeport-Signature: v1=<hex> beside the bearer header.'\n  location: header\n  header: Freeport-Timestamp, Freeport-Signature\n  how_to_obtain: Enable signed requests in Selling → Integrations to receive a signing secret (fpsig_…).\nnote: No OAuth2\
  \ flows are documented.\ndocs: https://docs.freeport.gg/guides/signing\n"
source_yaml_url: https://artifacts.apis.io/freeport-gg/authentication/freeport-gg-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Gaming
- Marketplace
- Virtual Goods
---
