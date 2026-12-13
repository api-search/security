---
anonymous_access: false
api_key_in: []
api_specs:
- filename: signetsentry-com-openapi-openapi.json
  format: json
  label: Signet Sentry API Openapi API
  slug: signet-sentry-api-openapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signetsentry-com/openapi/_original/signetsentry-com-openapi-openapi.json
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Signet Authentication
name_suffix: Authentication
oauth_flows: []
overview: Signet declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Signet
provider_slug: signetsentry-com
scheme_count: 1
schemes:
- evidence: 'Secret key sk_live_... On your server only, as Authorization: Bearer sk_live_... .'
  header: Authorization
  how_to_obtain: Created when you sign up via POST /v1/signup; returned as sk_live_... (or sk_test_...).
  location: header
  name: Secret API key
  type: http-bearer
slug: signetsentry-com-authentication
source_filename: signetsentry-com-authentication.yml
source_heading: Authentication Profile
source_url: https://signetsentry.com/guide/quickstart
source_yaml: "generated: '2026-12-06'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://signetsentry.com/guide/quickstart\nsources:\n- https://signetsentry.com/guide/quickstart\nschemes:\n- type: http-bearer\n  name: Secret API key\n  evidence: 'Secret key sk_live_... On your server only, as Authorization: Bearer sk_live_... .'\n  location: header\n  header: Authorization\n  how_to_obtain: Created when you sign up via POST /v1/signup; returned as sk_live_... (or sk_test_...).\ndocs: https://signetsentry.com/guide/quickstart\n"
source_yaml_url: https://artifacts.apis.io/signetsentry-com/authentication/signetsentry-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Fraud Prevention
- Identity Verification
- Device Intelligence
- Payments
---
