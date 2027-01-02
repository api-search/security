---
anonymous_access: false
api_key_in: []
api_specs:
- filename: laylo-openapi.json
  format: json
  label: Laylo API
  slug: laylo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laylo/openapi/laylo-openapi.json
auth_types: []
description: Authentication methods for Laylo API
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Laylo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Laylo declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Laylo
provider_slug: laylo
scheme_count: 3
schemes:
- evidence: All you need is an API key from your Laylo dashboard, and it only reaches your account.
  header: X-Api-Key
  how_to_obtain: Obtain an API key from the Laylo dashboard.
  location: header
  name: Single User API Key
  type: apiKey
- evidence: You get integrator credentials from Laylo, exchange them for an access token, and name each account by its creator id instead of collecting an API key from it.
  header: Authorization
  how_to_obtain: Obtain integrator credentials from Laylo and exchange them for an access token.
  location: header
  name: Enterprise Bearer Token
  type: http-bearer
- evidence: You use the same integrator credentials and access token, and send the token alongside the customer's key.
  header: Authorization
  how_to_obtain: Obtain integrator credentials from Laylo and exchange them for an access token.
  location: header
  name: Integrator Bearer Token
  type: http-bearer
slug: laylo-authentication
source_filename: laylo-authentication.yml
source_heading: Authentication Profile
source_url: https://developers.laylo.com/authentication/
source_yaml: "generated: '2026-12-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developers.laylo.com/authentication/\nsources:\n- https://developers.laylo.com/authentication/\n- https://developers.laylo.com/authentication.md\n- https://docs.laylo.com/en/articles/17006363-getting-started\ndescription: Authentication methods for Laylo API\nschemes:\n- type: apiKey\n  name: Single User API Key\n  evidence: All you need is an API key from your Laylo dashboard, and it only reaches your account.\n  location: header\n  header: X-Api-Key\n  how_to_obtain: Obtain an API key from the Laylo dashboard.\n- type: http-bearer\n  name: Enterprise Bearer Token\n  evidence: You get integrator credentials from Laylo, exchange them for an access token, and name each account by its creator id instead of collecting\n    an API key from it.\n  location: header\n  header: Authorization\n  how_to_obtain: Obtain integrator credentials from Laylo and exchange them for an access\
  \ token.\n- type: http-bearer\n  name: Integrator Bearer Token\n  evidence: You use the same integrator credentials and access token, and send the token alongside the customer's key.\n  location: header\n  header: Authorization\n  how_to_obtain: Obtain integrator credentials from Laylo and exchange them for an access token.\ndocs: https://developers.laylo.com/authentication/\n"
source_yaml_url: https://artifacts.apis.io/laylo/authentication/laylo-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Music
- Event
- FanCRM
- Software-as-a-Service
---
