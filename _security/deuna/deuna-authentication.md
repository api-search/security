---
anonymous_access: false
api_key_in: []
api_specs:
- filename: deuna-openapi-generated.yml
  format: yaml
  label: Deuna API
  slug: deuna-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deuna/openapi/_ae-authored/deuna-openapi-generated.yml
auth_types: []
description: Authentication methods for DEUNA APIs as documented.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Deuna Authentication
name_suffix: Authentication
oauth_flows: []
overview: Deuna declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Deuna
provider_slug: deuna
scheme_count: 2
schemes:
- evidence: A public API key identifies a client-side DEUNA integration.
  header: X-Api-Key
  how_to_obtain: Provided in the DEUNA merchant portal for client‑side use.
  location: header
  name: Public API key
  type: apiKey
- evidence: Use the private API key when your trusted backend calls a merchant endpoint. Merchant operations that use API‑key authorization expect the private key in X-Api-Key.
  header: X-Api-Key
  how_to_obtain: Generated in the DEUNA merchant portal and stored securely on the server.
  location: header
  name: Private API key
  type: apiKey
slug: deuna-authentication
source_filename: deuna-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.deuna.com/docs/dynamic-authentication/
source_yaml: "generated: '2026-11-30'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.deuna.com/docs/dynamic-authentication/\nsources:\n- https://docs.deuna.com/docs/dynamic-authentication/\n- https://docs.deuna.com/guides/authentication/\n- https://docs.deuna.com/guides/quickstart/\ndescription: Authentication methods for DEUNA APIs as documented.\nschemes:\n- type: apiKey\n  name: Public API key\n  evidence: A public API key identifies a client-side DEUNA integration.\n  location: header\n  header: X-Api-Key\n  how_to_obtain: Provided in the DEUNA merchant portal for client‑side use.\n- type: apiKey\n  name: Private API key\n  evidence: Use the private API key when your trusted backend calls a merchant endpoint. Merchant operations that use API‑key authorization expect\n    the private key in X-Api-Key.\n  location: header\n  header: X-Api-Key\n  how_to_obtain: Generated in the DEUNA merchant portal and stored securely on the server.\ndocs: https://docs.deuna.com/docs/dynamic-authentication/\n\
  note: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/deuna/authentication/deuna-authentication.yml
summary_line: 2 schemes
tags:
- Payments
- Payments Intelligence
- Payment Optimization
- Payment Infrastructure
- Subscription
- Marketplace Payments
---
