---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Sweet Security Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sweet Security declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Sweet Security
provider_slug: sweetsecurity
scheme_count: 1
schemes:
- credential_issuance: Obtain tenant api key & secret from Sweet platform (https://app.sweet.security) inside settings -> API Tokens, use the `Admin` role.
  description: Tenant API key and secret are exchanged for a short-lived access token (POST /v1/auth/token with body {apiKey, secret}; response {accessToken, expiresIn}); the token is then sent as a Bearer token on every request. Read from the first-party go-sweet client source (sweet/client.go), not exercised.
  name: api-key-secret-exchange
  scheme: bearer
  source: https://github.com/sweet-security/go-sweet/blob/main/sweet/client.go
  token_endpoint: /v1/auth/token
  type: http
slug: sweetsecurity-authentication
source_filename: sweetsecurity-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Sweet Security authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://github.com/sweet-security/terraform-provider-sweet/blob/main/docs/index.md\ndocs: https://registry.terraform.io/providers/sweet-security/sweet/latest/docs\nschemes:\n- name: api-key-secret-exchange\n  type: http\n  scheme: bearer\n  description: Tenant API key and secret are exchanged for a short-lived access token (POST /v1/auth/token with body {apiKey, secret}; response {accessToken, expiresIn}); the token is then sent as a Bearer\n    token on every request. Read from the first-party go-sweet client source (sweet/client.go), not exercised.\n  credential_issuance: Obtain tenant api key & secret from Sweet platform (https://app.sweet.security) inside settings -> API Tokens, use the `Admin` role.\n  token_endpoint: /v1/auth/token\n  source: https://github.com/sweet-security/go-sweet/blob/main/sweet/client.go\nbase_url_observed: https://eapi.sweet.security\nnote: Base URL is constructed\
  \ in go-sweet client.go (https://<subenv>--eapi.<env>.sweet.security, defaults collapse to eapi.sweet.security). Recorded as observed only; not called. The MCP server uses sign-in\n  with the user's Sweet account (\"Every request runs with your own Sweet permissions\") per the announcement blog.\n"
source_yaml_url: https://artifacts.apis.io/sweetsecurity/authentication/sweetsecurity-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Cloud Security
- AI Security
- CNAPP
- Runtime Security
- Detection and Response
- API Security
---
