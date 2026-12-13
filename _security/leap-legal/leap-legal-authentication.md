---
anonymous_access: false
api_key_in: []
api_specs:
- filename: leap-legal-openapi-generated.yml
  format: yaml
  label: LEAP Legal Software API
  slug: leap-legal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leap-legal/openapi/_ae-authored/leap-legal-openapi-generated.yml
auth_types: []
description: Authentication for LEAP API requires two credentials sent in separate headers.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: LEAP Legal Software Authentication
name_suffix: Authentication
oauth_flows: []
overview: LEAP Legal Software declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: LEAP Legal Software
provider_slug: leap-legal
scheme_count: 2
schemes:
- evidence: 'Every request to the gateway carries two credentials, in two separate headers: x-api-key — identifies your app'
  header: x-api-key
  how_to_obtain: Provided in the Security tab of your app in the LEAP Developer Console.
  location: header
  name: x-api-key
  type: apiKey
- evidence: 'Authorization: Bearer {access_token} — identifies the LEAP user whose data you are acting on'
  header: Authorization
  how_to_obtain: Obtain a bearer token via LEAP Auth as described in the Authorization documentation.
  location: header
  name: Authorization
  type: http-bearer
slug: leap-legal-authentication
source_filename: leap-legal-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.leap.build/api-reference/Getting-Started#your-sandbox-api-key-is-not-a-test-environment
source_yaml: "generated: '2026-12-10'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.leap.build/api-reference/Getting-Started#your-sandbox-api-key-is-not-a-test-environment\nsources:\n- https://developer.leap.build/api-reference/Getting-Started#your-sandbox-api-key-is-not-a-test-environment\n- https://developer.leap.build/api-reference/Getting-Started#sandbox-and-private-credentials\n- https://developer.leap.build/api-reference/Getting-Started\n- https://developer.leap.build/api-reference/Getting-Started#looking-for-something-else\ndescription: Authentication for LEAP API requires two credentials sent in separate headers.\nschemes:\n- type: apiKey\n  name: x-api-key\n  evidence: 'Every request to the gateway carries two credentials, in two separate headers: x-api-key — identifies your app'\n  location: header\n  header: x-api-key\n  how_to_obtain: Provided in the Security tab of your app in the LEAP Developer Console.\n- type: http-bearer\n  name:\
  \ Authorization\n  evidence: 'Authorization: Bearer {access_token} — identifies the LEAP user whose data you are acting on'\n  location: header\n  header: Authorization\n  how_to_obtain: Obtain a bearer token via LEAP Auth as described in the Authorization documentation.\ndocs: https://developer.leap.build/api-reference/Getting-Started#your-sandbox-api-key-is-not-a-test-environment\n"
source_yaml_url: https://artifacts.apis.io/leap-legal/authentication/leap-legal-authentication.yml
summary_line: 2 schemes
tags:
- Legal
- Legal Tech
- Practice Management
- Legal Accounting
- Trust Accounting
- Document Automation
---
