---
anonymous_access: false
api_key_in: []
api_specs:
- filename: swapwallet-app-default-api-openapi.yml
  format: yaml
  label: SwapWallet بازار API
  slug: swapwallet-app-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swapwallet-app/openapi/swapwallet-app-default-api-openapi.yml
- filename: swapwallet-app-examples-api-openapi.yml
  format: yaml
  label: SwapWallet Examples API
  slug: swapwallet-app-examples-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swapwallet-app/openapi/swapwallet-app-examples-api-openapi.yml
auth_types: []
description: Authenticate every request with your SwapWallet API key in the Authorization header as a Bearer token.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SwapWallet Authentication
name_suffix: Authentication
oauth_flows: []
overview: SwapWallet declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SwapWallet
provider_slug: swapwallet-app
scheme_count: 1
schemes:
- evidence: Every request is authenticated with your API key in the Authorization header.
  header: Authorization
  how_to_obtain: Create a key in the SwapWallet app under Profile › API key and choose Create new key.
  location: header
  name: Authorization
  type: apiKey
slug: swapwallet-app-authentication
source_filename: swapwallet-app-authentication.yml
source_heading: Authentication Profile
source_url: https://swapwallet.app/support/security/two-factor-authentication-account-security
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://swapwallet.app/support/security/two-factor-authentication-account-security\nsources:\n- https://swapwallet.app/support/security/two-factor-authentication-account-security\n- https://swapwallet.app/docs/authentication\n- https://swapwallet.app/docs/api/wallet/api-keys\n- https://swapwallet.app/docs/en/authentication\ndescription: Authenticate every request with your SwapWallet API key in the Authorization header as a Bearer token.\nschemes:\n- type: apiKey\n  name: Authorization\n  evidence: Every request is authenticated with your API key in the Authorization header.\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key in the SwapWallet app under Profile › API key and choose Create new key.\nnote: No OAuth2 or other authentication methods are documented.\ndocs: https://swapwallet.app/support/security/two-factor-authentication-account-security\n"
source_yaml_url: https://artifacts.apis.io/swapwallet-app/authentication/swapwallet-app-authentication.yml
summary_line: 1 scheme
tags: []
---
