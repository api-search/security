---
anonymous_access: false
api_key_in: []
api_specs:
- filename: salessignals-io-openapi-generated.yml
  format: yaml
  label: SalesSignals API
  slug: salessignals-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salessignals-io/openapi/_ae-authored/salessignals-io-openapi-generated.yml
auth_types: []
description: Authentication is performed by sending the API key as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SalesSignals Authentication
name_suffix: Authentication
oauth_flows: []
overview: SalesSignals declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SalesSignals
provider_slug: salessignals-io
scheme_count: 1
schemes:
- evidence: 'Send a GET request to any REST path in the table above, with your key as Authorization: Bearer ss_live_… , and you get JSON back.'
  header: Authorization
  how_to_obtain: Get an API key from the SalesSignals website; the key is shown once after payment or free trial.
  location: header
  name: Bearer
  type: http-bearer
slug: salessignals-io-authentication
source_filename: salessignals-io-authentication.yml
source_heading: Authentication Profile
source_url: https://salessignals.io/api
source_yaml: "generated: '2026-12-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://salessignals.io/api\nsources:\n- https://salessignals.io/api\ndescription: Authentication is performed by sending the API key as a Bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Send a GET request to any REST path in the table above, with your key as Authorization: Bearer ss_live_… , and you get JSON back.'\n  location: header\n  header: Authorization\n  how_to_obtain: Get an API key from the SalesSignals website; the key is shown once after payment or free trial.\nnote: No other authentication methods (apiKey, oauth2, http-basic, etc.) are documented on the page.\ndocs: https://salessignals.io/api\n"
source_yaml_url: https://artifacts.apis.io/salessignals-io/authentication/salessignals-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- PublicSector
- ITContracts
- SlackIntegration
- Calendar
- UK
---
