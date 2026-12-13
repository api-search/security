---
anonymous_access: false
api_key_in: []
api_specs:
- filename: juicer-openapi-generated.yml
  format: yaml
  label: Juicer.io API
  slug: juicer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/juicer/openapi/_ae-authored/juicer-openapi-generated.yml
auth_types: []
description: Authentication schemes for Juicer.io API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Juicer.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: Juicer.io declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Juicer.io
provider_slug: juicer
scheme_count: 1
schemes:
- evidence: 'All requests require a Bearer token in the Authorization header:'
  header: Authorization
  how_to_obtain: Create a permanent key on the API dashboard or request a temporary key via POST https://api.juicer.io/v1/authorize
  location: header
  name: Bearer token
  type: http-bearer
slug: juicer-authentication
source_filename: juicer-authentication.yml
source_heading: Authentication Profile
source_url: https://developers.juicer.io/authentication.md
source_yaml: "generated: '2026-12-05'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developers.juicer.io/authentication.md\nsources:\n- https://developers.juicer.io/authentication.md\n- https://developers.juicer.io/api-reference/quickstart/get-an-api-key-with-an-email-no-dashboard-no-prior-signup.md\n- https://developers.juicer.io/api-reference/social-accounts/generate-oauth-connection-link.md\n- https://developers.juicer.io/api-reference/webhooks/a-connected-social-accounts-token-expires-within-five-days.md\ndescription: Authentication schemes for Juicer.io API\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: 'All requests require a Bearer token in the Authorization header:'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a permanent key on the API dashboard or request a temporary key via POST https://api.juicer.io/v1/authorize\ndocs: https://developers.juicer.io/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/juicer/authentication/juicer-authentication.yml
summary_line: 1 scheme
tags:
- Social Media
- Aggregation
- Embeddings
- Marketing
---
