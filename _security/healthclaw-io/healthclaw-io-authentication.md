---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: HealthClaw Authentication
name_suffix: Authentication
oauth_flows: []
overview: HealthClaw declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: HealthClaw
provider_slug: healthclaw-io
scheme_count: 4
schemes:
- authorization_endpoint: https://healthclaw.io/r6/fhir/oauth/authorize
  capabilities:
  - launch-standalone
  - client-public
  - client-confidential-symmetric
  - context-standalone-patient
  - permission-patient
  - sso-openid-connect
  evidence: well-known/healthclaw-io-smart-configuration.json (probed 200) and the CapabilityStatement rest.security oauth-uris extension
  flows:
  - authorization_code
  name: smart-on-fhir-oauth2
  pkce:
  - S256
  registration_endpoint: https://healthclaw.io/r6/fhir/oauth/register
  revocation_endpoint: https://healthclaw.io/r6/fhir/oauth/revoke
  token_endpoint: https://healthclaw.io/r6/fhir/oauth/token
  type: oauth2
- description: Tenant-bound HMAC-SHA256 step-up token with a 128-bit nonce and a five-minute TTL, required for writes; minted at /r6/fhir/internal/step-up-token (per README/FAQ).
  evidence: https://healthclaw.io/faq
  header: X-Step-Up-Token
  in: header
  name: step-up-token
  type: apiKey
- description: Tenant identifier scoping every request; cross-tenant reads are blocked at the query layer.
  header: X-Tenant-Id
  in: header
  name: tenant-header
  type: apiKey
- description: Deployment-scoped bearer credential required on every request to the production MCP remotes; issued by the operator, not self-serve. The demo remote declares no required header.
  evidence: https://github.com/aks129/HealthClawGuardrails/blob/main/server.json
  header: Authorization
  name: mcp-bearer
  scheme: bearer
  type: http
slug: healthclaw-io-authentication
source_filename: healthclaw-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://healthclaw.io/r6/fhir/.well-known/smart-configuration\ndocs: https://healthclaw.io/wiki\nschemes:\n- name: smart-on-fhir-oauth2\n  type: oauth2\n  flows:\n  - authorization_code\n  pkce:\n  - S256\n  authorization_endpoint: https://healthclaw.io/r6/fhir/oauth/authorize\n  token_endpoint: https://healthclaw.io/r6/fhir/oauth/token\n  registration_endpoint: https://healthclaw.io/r6/fhir/oauth/register\n  revocation_endpoint: https://healthclaw.io/r6/fhir/oauth/revoke\n  capabilities:\n  - launch-standalone\n  - client-public\n  - client-confidential-symmetric\n  - context-standalone-patient\n  - permission-patient\n  - sso-openid-connect\n  evidence: well-known/healthclaw-io-smart-configuration.json (probed 200) and the CapabilityStatement rest.security oauth-uris\n    extension\n- name: step-up-token\n  type: apiKey\n  in: header\n  header: X-Step-Up-Token\n  description: Tenant-bound HMAC-SHA256 step-up token with a\
  \ 128-bit nonce and a five-minute TTL, required for writes; minted\n    at /r6/fhir/internal/step-up-token (per README/FAQ).\n  evidence: https://healthclaw.io/faq\n- name: tenant-header\n  type: apiKey\n  in: header\n  header: X-Tenant-Id\n  description: Tenant identifier scoping every request; cross-tenant reads are blocked at the query layer.\n- name: mcp-bearer\n  type: http\n  scheme: bearer\n  header: Authorization\n  description: Deployment-scoped bearer credential required on every request to the production MCP remotes; issued by the\n    operator, not self-serve. The demo remote declares no required header.\n  evidence: https://github.com/aks129/HealthClawGuardrails/blob/main/server.json\nhuman_confirmation: 'Clinical FHIR writes answer HTTP 428 until an X-Human-Confirmed header is present; the README states\n  the caller sets that header, so it is not a true human gate (issue #214). The action rail uses an out-of-band single-use\n  approval instead.'\n"
source_yaml_url: https://artifacts.apis.io/healthclaw-io/authentication/healthclaw-io-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Healthcare
- FHIR
- MCP
- AI Agents
- Guardrails
- PHI Redaction
- SMART on FHIR
- Open Source
- Audit
---
