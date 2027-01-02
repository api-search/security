---
anonymous_access: false
api_key_in: []
api_specs:
- filename: infinity-openapi-generated.yml
  format: yaml
  label: Infinity API
  slug: infinity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinity/openapi/_ae-authored/infinity-openapi-generated.yml
auth_types: []
description: Infinity API authenticates requests using a secret API key sent as a bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Infinity Authentication
name_suffix: Authentication
oauth_flows: []
overview: Infinity declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Infinity
provider_slug: infinity
scheme_count: 1
schemes:
- evidence: The Infinity API authenticates every request with a secret API key, sent as a bearer token.
  header: Authorization
  how_to_obtain: Sandbox keys are issued by our team. Contact us with your company name and we'll send you an `sk_test_` key. Live keys are created on the **Developers** page of the dashboard.
  location: header
  name: Bearer
  type: http-bearer
slug: infinity-authentication
source_filename: infinity-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.infinityapp.in/guides/authentication.md
source_yaml: "generated: '2026-12-17'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.infinityapp.in/guides/authentication.md\nsources:\n- https://docs.infinityapp.in/guides/authentication.md\n- https://docs.infinityapp.in/guides/quickstart.md\ndescription: Infinity API authenticates requests using a secret API key sent as a bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: The Infinity API authenticates every request with a secret API key, sent as a bearer token.\n  location: header\n  header: Authorization\n  how_to_obtain: Sandbox keys are issued by our team. Contact us with your company name and we'll send you an `sk_test_` key. Live keys are created\n    on the **Developers** page of the dashboard.\nnote: No other authentication schemes (apiKey, oauth2, http-basic, etc.) are documented.\ndocs: https://docs.infinityapp.in/guides/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/infinity/authentication/infinity-authentication.yml
summary_line: 1 scheme
tags:
- Fintech
- Payments
- International
- Freelancers
- Startups
- Company
---
