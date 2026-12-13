---
anonymous_access: false
api_key_in: []
api_specs:
- filename: realeyes-ai-openapi-generated.yml
  format: yaml
  label: Realeyes API
  slug: realeyes-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realeyes-ai/openapi/_ae-authored/realeyes-ai-openapi-generated.yml
auth_types: []
description: Authentication methods for VerifEye APIs
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Realeyes Authentication
name_suffix: Authentication
oauth_flows: []
overview: Realeyes declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Realeyes
provider_slug: realeyes-ai
scheme_count: 2
schemes:
- evidence: VerifEye APIs use API Key authentication with the Authorization header.
  header: Authorization
  how_to_obtain: Create and delete API keys in the VerifEye Developer Console on the API Key page (profile menu → API Key, or Home → View API Keys).
  location: header
  name: API Key
  type: apiKey
- evidence: JWT tokens provide time-limited authentication for client-side applications. Tokens are generated using the VerifEye Security API's /token/get endpoint.
  header: Authorization
  how_to_obtain: GET the token from the /token/get endpoint using an API Key in the Authorization header.
  location: header
  name: JWT Bearer Token
  token_url: https://verifeye-security-api-eu.realeyes.ai/v1/token/get
  type: http-bearer
slug: realeyes-ai-authentication
source_filename: realeyes-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://verifeye-docs.realeyes.ai/verifeye-apis/authentication/
source_yaml: "generated: '2026-11-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://verifeye-docs.realeyes.ai/verifeye-apis/authentication/\nsources:\n- https://verifeye-docs.realeyes.ai/verifeye-apis/authentication/\n- https://verifeye-docs.realeyes.ai/verifeye-apis/authentication/#managing-your-api-keys\n- https://verifeye-docs.realeyes.ai/redirect/\n- https://verifeye-docs.realeyes.ai/native-sdk/face-verification/getting-started/cpp.md\ndescription: Authentication methods for VerifEye APIs\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: VerifEye APIs use API Key authentication with the Authorization header.\n  location: header\n  header: Authorization\n  how_to_obtain: Create and delete API keys in the VerifEye Developer Console on the API Key page (profile menu → API Key, or Home → View API\n    Keys).\n- type: http-bearer\n  name: JWT Bearer Token\n  evidence: JWT tokens provide time-limited authentication for client-side applications. Tokens\
  \ are generated using the VerifEye Security API's\n    /token/get endpoint.\n  location: header\n  header: Authorization\n  token_url: https://verifeye-security-api-eu.realeyes.ai/v1/token/get\n  how_to_obtain: GET the token from the /token/get endpoint using an API Key in the Authorization header.\ndocs: https://verifeye-docs.realeyes.ai/verifeye-apis/authentication/\n"
source_yaml_url: https://artifacts.apis.io/realeyes-ai/authentication/realeyes-ai-authentication.yml
summary_line: 2 schemes
tags:
- Human Verification
- Artificial Intelligence
- Fraud Prevention
- API Platform
- Realeyes
---
