---
anonymous_access: false
api_key_in: []
api_specs:
- filename: swiftnodes-io-openapi-generated.yml
  format: yaml
  label: SwiftNodes API
  slug: swiftnodes-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swiftnodes-io/openapi/_ae-authored/swiftnodes-io-openapi-generated.yml
auth_types: []
description: Authentication schemes for SwiftNodes
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: SwiftNodes Authentication
name_suffix: Authentication
oauth_flows: []
overview: SwiftNodes declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: SwiftNodes
provider_slug: swiftnodes-io
scheme_count: 3
schemes:
- evidence: 'Every RPC request requires an API key. Pass it as a query parameter or header:'
  how_to_obtain: Create a free API key in the dashboard after signing in; the key is shown on the dashboard.
  location: query
  name: API Key
  type: apiKey
- evidence: 'Every RPC request requires an API key. Pass it as a query parameter or header:'
  header: x-api-key
  how_to_obtain: Create a free API key in the dashboard after signing in; the key is shown on the dashboard.
  location: header
  name: API Key
  type: apiKey
- evidence: Pass the session token in the x-session-token header on dashboard requests.
  header: x-session-token
  how_to_obtain: Obtain a session token by signing in via SIWE, email one‑time code, Google or GitHub; the token is returned after verification.
  location: header
  name: Session Token
  type: apiKey
slug: swiftnodes-io-authentication
source_filename: swiftnodes-io-authentication.yml
source_heading: Authentication Profile
source_url: https://swiftnodes.io/docs/authentication
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://swiftnodes.io/docs/authentication\nsources:\n- https://swiftnodes.io/docs/authentication\n- https://swiftnodes.io/docs/getting-started\ndescription: Authentication schemes for SwiftNodes\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: 'Every RPC request requires an API key. Pass it as a query parameter or header:'\n  location: query\n  how_to_obtain: Create a free API key in the dashboard after signing in; the key is shown on the dashboard.\n- type: apiKey\n  name: API Key\n  evidence: 'Every RPC request requires an API key. Pass it as a query parameter or header:'\n  location: header\n  header: x-api-key\n  how_to_obtain: Create a free API key in the dashboard after signing in; the key is shown on the dashboard.\n- type: apiKey\n  name: Session Token\n  evidence: Pass the session token in the x-session-token header on dashboard requests.\n  location: header\n  header:\
  \ x-session-token\n  how_to_obtain: Obtain a session token by signing in via SIWE, email one‑time code, Google or GitHub; the token is returned after verification.\nnote: OAuth2 flows are not documented on the provided pages.\ndocs: https://swiftnodes.io/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/swiftnodes-io/authentication/swiftnodes-io-authentication.yml
summary_line: 3 schemes
tags:
- Blockchain
- RPC
- Multi-Chain
- Cloud
---
