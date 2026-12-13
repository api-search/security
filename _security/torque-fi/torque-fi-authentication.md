---
anonymous_access: false
api_key_in: []
api_specs:
- filename: torque-fi-accounts-api-openapi.yml
  format: yaml
  label: Torque Accounts API
  slug: torque-fi-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/torque-fi/openapi/torque-fi-accounts-api-openapi.yml
- filename: torque-fi-capabilities-api-openapi.yml
  format: yaml
  label: Torque Capabilities API
  slug: torque-fi-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/torque-fi/openapi/torque-fi-capabilities-api-openapi.yml
- filename: torque-fi-connect-api-openapi.yml
  format: yaml
  label: Torque Connect API
  slug: torque-fi-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/torque-fi/openapi/torque-fi-connect-api-openapi.yml
- filename: torque-fi-decide-api-openapi.yml
  format: yaml
  label: Torque Decide API
  slug: torque-fi-decide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/torque-fi/openapi/torque-fi-decide-api-openapi.yml
- filename: torque-fi-execute-api-openapi.yml
  format: yaml
  label: Torque Execute API
  slug: torque-fi-execute-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/torque-fi/openapi/torque-fi-execute-api-openapi.yml
- filename: torque-fi-health-api-openapi.yml
  format: yaml
  label: Torque Health API
  slug: torque-fi-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/torque-fi/openapi/torque-fi-health-api-openapi.yml
- filename: torque-fi-intelligence-api-openapi.yml
  format: yaml
  label: Torque Intelligence API
  slug: torque-fi-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/torque-fi/openapi/torque-fi-intelligence-api-openapi.yml
- filename: torque-fi-mcp-api-openapi.yml
  format: yaml
  label: Torque MCP API
  slug: torque-fi-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/torque-fi/openapi/torque-fi-mcp-api-openapi.yml
- filename: torque-fi-read-api-openapi.yml
  format: yaml
  label: Torque Read API
  slug: torque-fi-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/torque-fi/openapi/torque-fi-read-api-openapi.yml
auth_types: []
description: Authentication methods as described on Torque documentation pages.
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Torque Authentication
name_suffix: Authentication
oauth_flows: []
overview: Torque declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Torque
provider_slug: torque-fi
scheme_count: 3
schemes:
- evidence: Use a business API key for server reads and wallet provisioning.
  header: Authorization
  how_to_obtain: Generate a business API key in the Torque dashboard under API Integration.
  location: header
  name: Business API Key
  type: http-bearer
- evidence: 'Smart Wallet JWT Authorization: Bearer <jwt>'
  header: Authorization
  how_to_obtain: Sign‑in via email code, passkey, Google, etc., to receive a JWT for the user’s wallet.
  location: header
  name: Smart Wallet JWT
  type: http-bearer
- evidence: 'Connect delegated JWT Authorization: Bearer <delegated_jwt>'
  header: Authorization
  how_to_obtain: 'Use the Connect OAuth flow: start an authorize request, obtain user consent, then exchange the callback code for a delegated JWT.'
  location: header
  name: Connect delegated JWT
  type: http-bearer
slug: torque-fi-authentication
source_filename: torque-fi-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.torque.fi/authentication
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.torque.fi/authentication\nsources:\n- https://docs.torque.fi/authentication\n- https://docs.torque.fi/quickstart\n- https://docs.torque.fi/quickstart#merchant\n- https://docs.torque.fi/quickstart#intelligence\ndescription: Authentication methods as described on Torque documentation pages.\nschemes:\n- type: http-bearer\n  name: Business API Key\n  evidence: Use a business API key for server reads and wallet provisioning.\n  location: header\n  header: Authorization\n  how_to_obtain: Generate a business API key in the Torque dashboard under API Integration.\n- type: http-bearer\n  name: Smart Wallet JWT\n  evidence: 'Smart Wallet JWT Authorization: Bearer <jwt>'\n  location: header\n  header: Authorization\n  how_to_obtain: Sign‑in via email code, passkey, Google, etc., to receive a JWT for the user’s wallet.\n- type: http-bearer\n  name: Connect delegated JWT\n  evidence:\
  \ 'Connect delegated JWT Authorization: Bearer <delegated_jwt>'\n  location: header\n  header: Authorization\n  how_to_obtain: 'Use the Connect OAuth flow: start an authorize request, obtain user consent, then exchange the callback code for a delegated\n    JWT.'\nnote: OAuth flow URLs and scopes are not explicitly listed on the provided pages; therefore they are omitted.\ndocs: https://docs.torque.fi/authentication\n"
source_yaml_url: https://artifacts.apis.io/torque-fi/authentication/torque-fi-authentication.yml
summary_line: 3 schemes
tags:
- Fintech
- Digital Wallet
- Non-custodial
- Payments
---
