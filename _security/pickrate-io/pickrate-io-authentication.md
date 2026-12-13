---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pickrate-io-public-api-openapi.yml
  format: yaml
  label: Pickrate Public API
  slug: pickrate-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pickrate-io/openapi/pickrate-io-public-api-openapi.yml
auth_types: []
description: Pickrate uses OAuth2 with JWT‑bearer and a custom claim grant to obtain access tokens.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Pickrate Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pickrate declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Pickrate
provider_slug: pickrate-io
scheme_count: 1
schemes:
- evidence: grant_type=urn:ietf:params:oauth:grant-type:jwt-bearer&assertion=<identity_assertion>&resource=https://pickrate.io/api/
  flows:
  - client_credentials
  - custom_claim
  how_to_obtain: Mint an ID‑JAG (JWT) from a trusted provider, then exchange it at the token endpoint; or complete a claim ceremony to obtain a claim token and exchange it.
  name: Pickrate OAuth
  scopes:
  - analytics.write
  - analytics.read
  token_url: https://pickrate.io/api/oauth2/token
  type: oauth2
slug: pickrate-io-authentication
source_filename: pickrate-io-authentication.yml
source_heading: Authentication Profile
source_url: https://pickrate.io/leaderboard/auth.md
source_yaml: "generated: '2026-11-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://pickrate.io/leaderboard/auth.md\nsources:\n- https://pickrate.io/leaderboard/auth.md\n- https://pickrate.io/auth.md\n- https://pickrate.io/leaderboard/auth/auth0.md\n- https://pickrate.io/setup.md\ndescription: Pickrate uses OAuth2 with JWT‑bearer and a custom claim grant to obtain access tokens.\nschemes:\n- type: oauth2\n  name: Pickrate OAuth\n  evidence: grant_type=urn:ietf:params:oauth:grant-type:jwt-bearer&assertion=<identity_assertion>&resource=https://pickrate.io/api/\n  flows:\n  - client_credentials\n  - custom_claim\n  token_url: https://pickrate.io/api/oauth2/token\n  scopes:\n  - analytics.write\n  - analytics.read\n  how_to_obtain: Mint an ID‑JAG (JWT) from a trusted provider, then exchange it at the token endpoint; or complete a claim ceremony to obtain\n    a claim token and exchange it.\ndocs: https://pickrate.io/leaderboard/auth.md\n"
source_yaml_url: https://artifacts.apis.io/pickrate-io/authentication/pickrate-io-authentication.yml
summary_line: 1 scheme
tags:
- Analytics
- AI Agents
- Web traffic
- Agent Monitoring
---
