---
anonymous_access: false
api_key_in: []
api_specs:
- filename: renewly-gg-openapi-generated.yml
  format: yaml
  label: Renewly API
  slug: renewly-gg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/renewly-gg/openapi/_ae-authored/renewly-gg-openapi-generated.yml
auth_types: []
description: Authentication methods described in Renewly documentation
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Renewly Authentication
name_suffix: Authentication
oauth_flows: []
overview: Renewly declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Renewly
provider_slug: renewly-gg
scheme_count: 2
schemes:
- evidence: OAuth is the sign-in-and-approve method described on this page.
  flows:
  - authorization_code
  header: Authorization
  how_to_obtain: User signs in on renewly.gg, approves the connection on the approval screen, and the app receives an access code that is used as a bearer token.
  location: header
  name: Renewly OAuth (MCP)
  type: oauth2
- evidence: Renewly also supports API keys, which suit scripts and automated jobs that run with nobody at the keyboard.
  how_to_obtain: API keys are generated in the Renewly UI under API & integrations.
  name: Renewly API Key
  type: apiKey
slug: renewly-gg-authentication
source_filename: renewly-gg-authentication.yml
source_heading: Authentication Profile
source_url: https://renewly.gg/help/mcp-oauth
source_yaml: "generated: '2026-11-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://renewly.gg/help/mcp-oauth\nsources:\n- https://renewly.gg/help/mcp-oauth\n- https://renewly.gg/blog/auth-and-privacy-hardening-may-2026\n- https://renewly.gg/help/getting-started\ndescription: Authentication methods described in Renewly documentation\nschemes:\n- type: oauth2\n  name: Renewly OAuth (MCP)\n  evidence: OAuth is the sign-in-and-approve method described on this page.\n  location: header\n  header: Authorization\n  flows:\n  - authorization_code\n  how_to_obtain: User signs in on renewly.gg, approves the connection on the approval screen, and the app receives an access code that is used\n    as a bearer token.\n- type: apiKey\n  name: Renewly API Key\n  evidence: Renewly also supports API keys, which suit scripts and automated jobs that run with nobody at the keyboard.\n  how_to_obtain: API keys are generated in the Renewly UI under API & integrations.\ndocs:\
  \ https://renewly.gg/help/mcp-oauth\n"
source_yaml_url: https://artifacts.apis.io/renewly-gg/authentication/renewly-gg-authentication.yml
summary_line: 2 schemes
tags:
- Software-as-a-Service
- Vendor Management
- Contract Renewal
- Automation
- B2B
---
