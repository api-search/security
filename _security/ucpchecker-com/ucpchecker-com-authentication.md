---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ucpchecker-com-openapi-generated.yml
  format: yaml
  label: UCP Checker API
  slug: ucpchecker-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ucpchecker-com/openapi/_ae-authored/ucpchecker-com-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: UCP Checker Authentication
name_suffix: Authentication
oauth_flows: []
overview: UCP Checker declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: UCP Checker
provider_slug: ucpchecker-com
scheme_count: 2
schemes:
- evidence: Create a long-lived API key for MCP agent authentication (bearer token).
  header: Authorization
  how_to_obtain: Use the create_api_key MCP tool to generate a long‑lived API key.
  location: header
  name: API Key
  type: http-bearer
- evidence: MUST send a Signature-Agent header alongside UCP-Agent, not instead of it.
  header: Signature-Agent
  how_to_obtain: Publish signing keys in the /.well-known/ucp profile and include a Signature-Agent header per the spec.
  location: header
  name: Web Bot Auth signature
  type: other
slug: ucpchecker-com-authentication
source_filename: ucpchecker-com-authentication.yml
source_heading: Authentication Profile
source_url: https://ucpchecker.com/blog/ucp-payment-authentication-negotiated-terms
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://ucpchecker.com/blog/ucp-payment-authentication-negotiated-terms\nsources:\n- https://ucpchecker.com/blog/ucp-payment-authentication-negotiated-terms\n- https://ucpchecker.com/capabilities/payment-authentication\n- https://ucpchecker.com/mcp-tools/create-api-key\n- https://ucpchecker.com/blog/ucp-web-bot-auth-backport-2026-04-08\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: Create a long-lived API key for MCP agent authentication (bearer token).\n  location: header\n  header: Authorization\n  how_to_obtain: Use the create_api_key MCP tool to generate a long‑lived API key.\n- type: other\n  name: Web Bot Auth signature\n  evidence: MUST send a Signature-Agent header alongside UCP-Agent, not instead of it.\n  location: header\n  header: Signature-Agent\n  how_to_obtain: Publish signing keys in the /.well-known/ucp profile and include a Signature-Agent header\
  \ per the spec.\ndocs: https://ucpchecker.com/blog/ucp-payment-authentication-negotiated-terms\n"
source_yaml_url: https://artifacts.apis.io/ucpchecker-com/authentication/ucpchecker-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Validation
- Commerce
- Open Source
---
