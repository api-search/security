---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pokerdata-io-grading-api-openapi.yml
  format: yaml
  label: PokerData Grading API
  slug: pokerdata-io-grading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokerdata-io/openapi/pokerdata-io-grading-api-openapi.yml
- filename: pokerdata-io-nlhe-api-openapi.yml
  format: yaml
  label: PokerData NLHE API
  slug: pokerdata-io-nlhe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokerdata-io/openapi/pokerdata-io-nlhe-api-openapi.yml
- filename: pokerdata-io-nlhe-mtt-8-max-api-openapi.yml
  format: yaml
  label: PokerData NLHE MTT 8-max API
  slug: pokerdata-io-nlhe-mtt-8-max-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokerdata-io/openapi/pokerdata-io-nlhe-mtt-8-max-api-openapi.yml
- filename: pokerdata-io-plo-6-max-api-openapi.yml
  format: yaml
  label: PokerData PLO 6-max API
  slug: pokerdata-io-plo-6-max-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokerdata-io/openapi/pokerdata-io-plo-6-max-api-openapi.yml
- filename: pokerdata-io-plo-9-max-api-openapi.yml
  format: yaml
  label: PokerData PLO 9-max API
  slug: pokerdata-io-plo-9-max-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokerdata-io/openapi/pokerdata-io-plo-9-max-api-openapi.yml
- filename: pokerdata-io-postflop-api-openapi.yml
  format: yaml
  label: PokerData Postflop API
  slug: pokerdata-io-postflop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokerdata-io/openapi/pokerdata-io-postflop-api-openapi.yml
- filename: pokerdata-io-replays-api-openapi.yml
  format: yaml
  label: PokerData Replays API
  slug: pokerdata-io-replays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokerdata-io/openapi/pokerdata-io-replays-api-openapi.yml
- filename: pokerdata-io-requests-api-openapi.yml
  format: yaml
  label: PokerData Requests API
  slug: pokerdata-io-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokerdata-io/openapi/pokerdata-io-requests-api-openapi.yml
auth_types: []
description: Authentication schemes for PokerData APIs
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: PokerData Authentication
name_suffix: Authentication
oauth_flows: []
overview: PokerData declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: PokerData
provider_slug: pokerdata-io
scheme_count: 3
schemes:
- evidence: Authenticate with an API key sent as a Bearer header.
  header: Authorization
  how_to_obtain: Copy your pdk_ key from the PokerData API dashboard.
  location: header
  name: Authorization
  type: apiKey
- evidence: requests are authenticated by your Clerk session cookie on www.pokerstudy.ai
  how_to_obtain: Sign in to Poker Study AI with a Studio subscription; the session cookie is set in the browser.
  location: cookie
  name: Clerk session cookie
  type: other
- evidence: OAuth uses the authorization-code flow with PKCE ( S256 )
  flows:
  - authorization_code
  how_to_obtain: Sign in to a PokerData account and follow the OAuth 2.0 authorization‑code with PKCE flow as described in the MCP documentation.
  name: MCP OAuth
  type: oauth2
slug: pokerdata-io-authentication
source_filename: pokerdata-io-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.pokerdata.io/authentication
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.pokerdata.io/authentication\nsources:\n- https://docs.pokerdata.io/authentication\n- https://docs.pokerdata.io/authentication/\ndescription: Authentication schemes for PokerData APIs\nschemes:\n- type: apiKey\n  name: Authorization\n  evidence: Authenticate with an API key sent as a Bearer header.\n  location: header\n  header: Authorization\n  how_to_obtain: Copy your pdk_ key from the PokerData API dashboard.\n- type: other\n  name: Clerk session cookie\n  evidence: requests are authenticated by your Clerk session cookie on www.pokerstudy.ai\n  location: cookie\n  how_to_obtain: Sign in to Poker Study AI with a Studio subscription; the session cookie is set in the browser.\n- type: oauth2\n  name: MCP OAuth\n  evidence: OAuth uses the authorization-code flow with PKCE ( S256 )\n  flows:\n  - authorization_code\n  how_to_obtain: Sign in to a PokerData account and follow\
  \ the OAuth 2.0 authorization‑code with PKCE flow as described in the MCP documentation.\ndocs: https://docs.pokerdata.io/authentication\n"
source_yaml_url: https://artifacts.apis.io/pokerdata-io/authentication/pokerdata-io-authentication.yml
summary_line: 3 schemes
tags:
- Poker
- GTO
- solver
- NLHE
- PLO
---
