---
anonymous_access: false
api_key_in: []
api_specs:
- filename: stxapp-io-openapi-generated.yml
  format: yaml
  label: STX Prediction Platform API
  slug: stxapp-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stxapp-io/openapi/_ae-authored/stxapp-io-openapi-generated.yml
auth_types:
- other
description: Authentication methods for STX Prediction Platform
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: STX Prediction Platform Authentication
name_suffix: Authentication
oauth_flows: []
overview: STX Prediction Platform secures its APIs with other across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: STX Prediction Platform
provider_slug: stxapp-io
scheme_count: 1
schemes:
- evidence: 'Every request you make with an API key is signed. There is no login call, no session, and no token to refresh:'
  header: X-STX-ACCESS-KEY
  how_to_obtain: Generate an Ed25519 key pair and register the public key in the STX account UI under Account → API Keys.
  location: header
  name: Ed25519 request signing
  type: other
slug: stxapp-io-authentication
source_filename: stxapp-io-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.stxapp.io/api/authentication.md
source_yaml: "generated: '2026-12-31'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.stxapp.io/api/authentication.md\nsources:\n- https://docs.stxapp.io/api/authentication.md\n- https://docs.stxapp.io/oauth.md\n- https://docs.stxapp.io/oauth/authorization-flow.md\n- https://docs.stxapp.io/oauth/connect-your-stx-account.md\ndescription: Authentication methods for STX Prediction Platform\nschemes:\n- type: other\n  name: Ed25519 request signing\n  evidence: 'Every request you make with an API key is signed. There is no login call, no session, and no token to refresh:'\n  location: header\n  header: X-STX-ACCESS-KEY\n  how_to_obtain: Generate an Ed25519 key pair and register the public key in the STX account UI under Account → API Keys.\ndocs: https://docs.stxapp.io/api/authentication.md\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/stxapp-io/authentication/stxapp-io-authentication.yml
summary_line: other · 1 scheme
tags:
- Company
- Prediction-Market
- Finance
- CFTC-Regulated
- API
---
