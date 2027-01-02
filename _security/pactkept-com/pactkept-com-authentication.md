---
anonymous_access: true
api_key_in: []
api_specs:
- filename: pactkept-com-changes-api-openapi.yml
  format: yaml
  label: PactKept Changes API
  slug: pactkept-com-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pactkept-com/openapi/pactkept-com-changes-api-openapi.yml
- filename: pactkept-com-check-api-openapi.yml
  format: yaml
  label: PactKept Check API
  slug: pactkept-com-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pactkept-com/openapi/pactkept-com-check-api-openapi.yml
- filename: pactkept-com-deal-api-openapi.yml
  format: yaml
  label: PactKept Deal API
  slug: pactkept-com-deal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pactkept-com/openapi/pactkept-com-deal-api-openapi.yml
- filename: pactkept-com-directory-api-openapi.yml
  format: yaml
  label: PactKept Directory API
  slug: pactkept-com-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pactkept-com/openapi/pactkept-com-directory-api-openapi.yml
- filename: pactkept-com-log-api-openapi.yml
  format: yaml
  label: PactKept Log API
  slug: pactkept-com-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pactkept-com/openapi/pactkept-com-log-api-openapi.yml
- filename: pactkept-com-mcp-api-openapi.yml
  format: yaml
  label: PactKept MCP API
  slug: pactkept-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pactkept-com/openapi/pactkept-com-mcp-api-openapi.yml
- filename: pactkept-com-proof-api-openapi.yml
  format: yaml
  label: PactKept Proof API
  slug: pactkept-com-proof-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pactkept-com/openapi/pactkept-com-proof-api-openapi.yml
- filename: pactkept-com-receipt-api-openapi.yml
  format: yaml
  label: PactKept Receipt API
  slug: pactkept-com-receipt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pactkept-com/openapi/pactkept-com-receipt-api-openapi.yml
- filename: pactkept-com-record-api-openapi.yml
  format: yaml
  label: PactKept Record API
  slug: pactkept-com-record-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pactkept-com/openapi/pactkept-com-record-api-openapi.yml
- filename: pactkept-com-registries-api-openapi.yml
  format: yaml
  label: PactKept Registries API
  slug: pactkept-com-registries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pactkept-com/openapi/pactkept-com-registries-api-openapi.yml
- filename: pactkept-com-status-api-openapi.yml
  format: yaml
  label: PactKept Status API
  slug: pactkept-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pactkept-com/openapi/pactkept-com-status-api-openapi.yml
- filename: pactkept-com-well-known-api-openapi.yml
  format: yaml
  label: PactKept .well Known API
  slug: pactkept-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pactkept-com/openapi/pactkept-com-well-known-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: PactKept Authentication
name_suffix: Authentication
oauth_flows: []
overview: PactKept declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: PactKept
provider_slug: pactkept-com
scheme_count: 3
schemes:
- applies_to: public REST API (all 28 OpenAPI paths) and https://pactkept.com/mcp/open
  evidence: '"No account, no key, no fee." (GET /check, llms-full.txt); "With no account: https://pactkept.com/mcp/open (streamable HTTP, POST, no session, no sign-in)."'
  name: none
  type: none
- applies_to: POST /deal/direct, POST /deal/direct/{deal_id}/sign, POST /deal/direct/{deal_id}/outcome
  evidence: '"The agent''s own ed25519 key is the only authority: no account, no API key." signature = "ed25519:" + 128 hex over the UTF-8 text of terms_hash.'
  name: agent-ed25519-signature
  type: request-signature
- applies_to: https://pactkept.com/mcp (full connector)
  evidence: 'developers.html: "exposes Streamable HTTP over HTTPS with OAuth 2.0 (PKCE)"; llms-full.txt: "It answers 401 until the client signs in, then serves every tool".'
  flow: authorizationCode (PKCE)
  name: mcp-oauth2-pkce
  type: oauth2
slug: pactkept-com-authentication
source_filename: pactkept-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://pactkept.com/llms-full.txt\ndocs: https://pactkept.com/developers.html\nsummary: The public REST reads (GET /check, /directory, /registries, /changes, /log, receipts) and the direct-deal and verify POSTs need no account and no API key. The OpenAPI declares no securitySchemes. For direct deals, the agent's own Ed25519 key is the only authority (it signs terms_hash and outcome_hash). The full MCP connector at /mcp uses OAuth 2.0 with PKCE and answers 401 until the client signs in. The open MCP endpoint at /mcp/open needs no sign-in.\nschemes:\n- name: none\n  type: none\n  applies_to: public REST API (all 28 OpenAPI paths) and https://pactkept.com/mcp/open\n  evidence: '\"No account, no key, no fee.\" (GET /check, llms-full.txt); \"With no account: https://pactkept.com/mcp/open (streamable HTTP, POST, no session, no sign-in).\"'\n- name: agent-ed25519-signature\n  type: request-signature\n  applies_to: POST /deal/direct,\
  \ POST /deal/direct/{deal_id}/sign, POST /deal/direct/{deal_id}/outcome\n  evidence: '\"The agent''s own ed25519 key is the only authority: no account, no API key.\" signature = \"ed25519:\" + 128 hex over the UTF-8 text of terms_hash.'\n- name: mcp-oauth2-pkce\n  type: oauth2\n  flow: authorizationCode (PKCE)\n  applies_to: https://pactkept.com/mcp (full connector)\n  evidence: 'developers.html: \"exposes Streamable HTTP over HTTPS with OAuth 2.0 (PKCE)\"; llms-full.txt: \"It answers 401 until the client signs in, then serves every tool\".'\nresponse_signing:\n  algorithm: Ed25519\n  keys: https://pactkept.com/.well-known/pactkept-keys.json\n  jwks: https://pactkept.com/.well-known/jwks.json\n  note: Each answer comes back as {answer, signature}, signed over canonical JSON. The key file names a DNS TXT record (second_channel) that publishes the active key outside the web host.\n"
source_yaml_url: https://artifacts.apis.io/pactkept-com/authentication/pactkept-com-authentication.yml
summary_line: 3 schemes
tags:
- Company
- AI Agents
- Agentic Commerce
- Arbitration
- Reputation
- Trust
- Business Verification
- MCP
---
