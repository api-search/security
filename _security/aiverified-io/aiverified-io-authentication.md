---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: AI Verified Authentication
name_suffix: Authentication
oauth_flows: []
overview: AI Verified declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: AI Verified
provider_slug: aiverified-io
scheme_count: 1
schemes:
- applies_to:
  - https://aiverified.io/api/v1/verify
  - https://aiverified.io/mcp
  text: 'No authentication: the endpoint is public and read-only. No API key, OAuth or account is needed.'
  type: none
slug: aiverified-io-authentication
source_filename: aiverified-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: AI Verified authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://aiverified.io/.well-known/mcp.json\ndocs: https://aiverified.io/llms.txt\nschemes:\n- type: none\n  applies_to:\n  - https://aiverified.io/api/v1/verify\n  - https://aiverified.io/mcp\n  text: 'No authentication: the endpoint is public and read-only. No API key, OAuth or account is needed.'\nsummary: Public, anonymous access to the verification API and MCP server; owner accounts on the website use Clerk (per the privacy policy) and are not an API surface.\n"
source_yaml_url: https://artifacts.apis.io/aiverified-io/authentication/aiverified-io-authentication.yml
summary_line: 1 scheme
tags:
- Business Identity
- Business Verification
- Registry
- MCP
- JSON-LD
- Licensing
- Local Business
- Company
---
