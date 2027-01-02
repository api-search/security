---
anonymous_access: false
api_key_in: []
api_specs:
- filename: bizverify-account-api-openapi.yml
  format: yaml
  label: BizVerify Account API
  slug: bizverify-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bizverify/openapi/bizverify-account-api-openapi.yml
- filename: bizverify-auth-api-openapi.yml
  format: yaml
  label: BizVerify Auth API
  slug: bizverify-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bizverify/openapi/bizverify-auth-api-openapi.yml
- filename: bizverify-billing-api-openapi.yml
  format: yaml
  label: BizVerify Billing API
  slug: bizverify-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bizverify/openapi/bizverify-billing-api-openapi.yml
- filename: bizverify-entities-api-openapi.yml
  format: yaml
  label: BizVerify Entities API
  slug: bizverify-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bizverify/openapi/bizverify-entities-api-openapi.yml
- filename: bizverify-meta-api-openapi.yml
  format: yaml
  label: BizVerify Meta API
  slug: bizverify-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bizverify/openapi/bizverify-meta-api-openapi.yml
- filename: bizverify-public-api-openapi.yml
  format: yaml
  label: BizVerify Public API
  slug: bizverify-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bizverify/openapi/bizverify-public-api-openapi.yml
- filename: bizverify-search-api-openapi.yml
  format: yaml
  label: BizVerify Search API
  slug: bizverify-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bizverify/openapi/bizverify-search-api-openapi.yml
- filename: bizverify-tools-api-openapi.yml
  format: yaml
  label: BizVerify Tools API
  slug: bizverify-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bizverify/openapi/bizverify-tools-api-openapi.yml
- filename: bizverify-verification-api-openapi.yml
  format: yaml
  label: BizVerify Verification API
  slug: bizverify-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bizverify/openapi/bizverify-verification-api-openapi.yml
auth_types: []
description: BizVerify uses API key authentication.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: BizVerify Authentication
name_suffix: Authentication
oauth_flows: []
overview: BizVerify declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: BizVerify
provider_slug: bizverify
scheme_count: 1
schemes:
- evidence: Authenticate with an API key via the X-API-Key header.
  header: X-API-Key
  how_to_obtain: Obtain an API key by sending a POST request to /v1/auth/request-access with your email and accept_terms=true, then verify the emailed 6‑digit code via POST /v1/auth/verify-access to receive the API key.
  location: header
  name: X-API-Key
  type: apiKey
slug: bizverify-authentication
source_filename: bizverify-authentication.yml
source_heading: Authentication Profile
source_url: https://api.bizverify.co/reference/#tag/auth
source_yaml: "generated: '2026-12-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://api.bizverify.co/reference/#tag/auth\nsources:\n- https://api.bizverify.co/reference/#tag/auth\n- https://api.bizverify.co/reference/#description/introduction\n- https://docs.bizverify.co/quickstart/\n- https://docs.bizverify.co/mcp/setup/\ndescription: BizVerify uses API key authentication.\nschemes:\n- type: apiKey\n  name: X-API-Key\n  evidence: Authenticate with an API key via the X-API-Key header.\n  location: header\n  header: X-API-Key\n  how_to_obtain: Obtain an API key by sending a POST request to /v1/auth/request-access with your email and accept_terms=true, then verify the\n    emailed 6‑digit code via POST /v1/auth/verify-access to receive the API key.\nnote: No other authentication schemes (OAuth, HTTP basic, etc.) are documented on the provided pages.\ndocs: https://api.bizverify.co/reference/#tag/auth\n"
source_yaml_url: https://artifacts.apis.io/bizverify/authentication/bizverify-authentication.yml
summary_line: 1 scheme
tags:
- Business Verification
- KYB
- Entity Verification
- Compliance
- MCP
- Agent-Native
- Developer Tools
---
