---
anonymous_access: true
api_key_in: []
api_specs:
- filename: dontbreak-io-openapi-generated.yml
  format: yaml
  label: DontBreak CI/CD API
  slug: dontbreak-ci-cd-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dontbreak-io/openapi/_ae-authored/dontbreak-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: DontBreak Authentication
name_suffix: Authentication
oauth_flows: []
overview: DontBreak declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: DontBreak
provider_slug: dontbreak-io
scheme_count: 2
schemes:
- applies_to: DontBreak CI/CD API
  description: 'An API key and a secret made on More → CI/CD pipelines → Make a key (Owners and Administrators only). The key goes in "Authorization: Bearer {API_KEY}"; starting a group also needs {"secret":"{SECRET}"} in the JSON body. Tokens from Settings → API tokens are refused with 403 "Invalid ability provided.". Send Accept: application/json or a wrong key redirects to the sign-in page.'
  header: Authorization
  in: header
  name: bearerApiKeyAndSecret
  scheme: bearer
  type: http
- applies_to: DontBreak MCP Server
  description: The MCP server at https://app.dontbreak.io/mcp needs no sign-in and no API key.
  name: none
  type: none
slug: dontbreak-io-authentication
source_filename: dontbreak-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://docs.dontbreak.io/ci-cd-integration.md\ndocs: https://docs.dontbreak.io/ci-cd-integration.md\nschemes:\n- name: bearerApiKeyAndSecret\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  applies_to: DontBreak CI/CD API\n  description: 'An API key and a secret made on More → CI/CD pipelines → Make a key (Owners and Administrators only). The key goes in \"Authorization: Bearer {API_KEY}\"; starting a group also needs {\"secret\":\"{SECRET}\"} in the JSON body. Tokens from Settings → API tokens are refused with 403 \"Invalid ability provided.\". Send Accept: application/json or a wrong key redirects to the sign-in page.'\n- name: none\n  type: none\n  applies_to: DontBreak MCP Server\n  description: The MCP server at https://app.dontbreak.io/mcp needs no sign-in and no API key.\nkey_management:\n  rotation: More → Make a new key on CI/CD pipelines makes a new key and secret and stops the old pair at\
  \ once.\n  revocation: Delete the cicd-… token on Settings → API tokens, or turn the key's switch off.\ndocs_also:\n- https://docs.dontbreak.io/api-tokens.md\n"
source_yaml_url: https://artifacts.apis.io/dontbreak-io/authentication/dontbreak-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Synthetic Monitoring
- Checkout Monitoring
- End-to-End Testing
- E-Commerce
- Shopify
- WooCommerce
- CI/CD
- MCP
- No-Code Testing
---
