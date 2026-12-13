---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sendguard-ai-agent-signup-api-openapi.yml
  format: yaml
  label: SendGuard Agent signup API
  slug: sendguard-ai-agent-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendguard-ai/openapi/sendguard-ai-agent-signup-api-openapi.yml
- filename: sendguard-ai-billing-api-openapi.yml
  format: yaml
  label: SendGuard Billing API
  slug: sendguard-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendguard-ai/openapi/sendguard-ai-billing-api-openapi.yml
- filename: sendguard-ai-preflight-api-openapi.yml
  format: yaml
  label: SendGuard Preflight API
  slug: sendguard-ai-preflight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendguard-ai/openapi/sendguard-ai-preflight-api-openapi.yml
- filename: sendguard-ai-verification-api-openapi.yml
  format: yaml
  label: SendGuard Verification API
  slug: sendguard-ai-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendguard-ai/openapi/sendguard-ai-verification-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SendGuard Authentication
name_suffix: Authentication
oauth_flows: []
overview: SendGuard declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SendGuard
provider_slug: sendguard-ai
scheme_count: 1
schemes:
- evidence: For agents this is the OAuth device authorization flow, standardized as RFC 8628.
  name: OAuth Device Authorization
  scopes:
  - preflight:read
  - verify:create
  - billing:topup
  - billing:autorecharge
  type: oauth2
slug: sendguard-ai-authentication
source_filename: sendguard-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://sendguard.ai/blog/how-an-ai-agent-can-get-an-api-key-and-buy-credits-with-human-approval/
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://sendguard.ai/blog/how-an-ai-agent-can-get-an-api-key-and-buy-credits-with-human-approval/\nsources:\n- https://sendguard.ai/blog/how-an-ai-agent-can-get-an-api-key-and-buy-credits-with-human-approval/\nschemes:\n- type: oauth2\n  name: OAuth Device Authorization\n  evidence: For agents this is the OAuth device authorization flow, standardized as RFC 8628.\n  scopes:\n  - preflight:read\n  - verify:create\n  - billing:topup\n  - billing:autorecharge\ndocs: https://sendguard.ai/blog/how-an-ai-agent-can-get-an-api-key-and-buy-credits-with-human-approval/\n"
source_yaml_url: https://artifacts.apis.io/sendguard-ai/authentication/sendguard-ai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Email
- Pre‑send
- Decisions
---
