---
anonymous_access: false
api_key_in: []
api_specs:
- filename: convox-openapi-generated.yml
  format: yaml
  label: Convox API
  slug: convox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convox/openapi/_ae-authored/convox-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Convox Authentication
name_suffix: Authentication
oauth_flows: []
overview: Convox declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Convox
provider_slug: convox
scheme_count: 2
schemes:
- evidence: Receivers verify the Convox-Signature header to confirm the payload originated from your Rack and was not tampered with in transit.
  header: Convox-Signature
  location: header
  name: Convox-Signature
  type: hmac
- evidence: 'Generate a CLI token from the Console Account page and authenticate with your Convox account: $ convox login console.convox.com -t <CLI Token> Authenticating with console.convox.com... OK'
  how_to_obtain: Generate a CLI token from the Console Account page.
  location: query
  name: CLI token
  type: other
slug: convox-authentication
source_filename: convox-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.convox.com/console/webhook-signing
source_yaml: "generated: '2026-11-29'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.convox.com/console/webhook-signing\nsources:\n- https://docs.convox.com/console/webhook-signing\n- https://docs.convox.com/getting-started/introduction\n- https://docs.convox.com/cloud/getting-started\n- https://docs.convox.com/getting-started/introduction#create-a-free-convox-account\nschemes:\n- type: hmac\n  name: Convox-Signature\n  evidence: Receivers verify the Convox-Signature header to confirm the payload originated from your Rack and was not tampered with in transit.\n  location: header\n  header: Convox-Signature\n- type: other\n  name: CLI token\n  evidence: 'Generate a CLI token from the Console Account page and authenticate with your Convox account: $ convox login console.convox.com -t\n    <CLI Token> Authenticating with console.convox.com... OK'\n  location: query\n  how_to_obtain: Generate a CLI token from the Console Account page.\ndocs: https://docs.convox.com/console/webhook-signing\n"
source_yaml_url: https://artifacts.apis.io/convox/authentication/convox-authentication.yml
summary_line: 2 schemes
tags:
- Company
---
