---
anonymous_access: false
api_key_in: []
api_specs:
- filename: wakeshift-openapi-generated.yml
  format: yaml
  label: Wakeshift API
  slug: wakeshift-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wakeshift/openapi/_ae-authored/wakeshift-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Wakeshift Authentication
name_suffix: Authentication
oauth_flows: []
overview: Wakeshift declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Wakeshift
provider_slug: wakeshift
scheme_count: 2
schemes:
- bearerFormat: JWS (EdDSA, typ app+jwt)
  description: 'The app key is an Ed25519 private key that is never sent; each request carries Authorization: Bearer <assertion>, a compact JWS with header {"alg":"EdDSA","typ":"app+jwt","kid"} and claims iss/sub (app ID or kid), aud https://app.wakeshift.ai/api/apps, iat, exp = iat + 120, jti. Assertions that expired, live longer than 5 minutes, are issued more than a minute in the future, lack jti, or reuse one are refused.'
  name: signed-assertion
  scheme: bearer
  type: http
- description: Publish URLs take no authentication unless a Standard Webhooks signing secret (whsec_...) is set; then only posts signed with it are accepted (401 invalid_signature otherwise).
  docs: https://wakeshift.ai/docs/publish-urls#signed-webhooks
  name: publish-url-signing
  type: webhook-signature
slug: wakeshift-authentication
source_filename: wakeshift-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Wakeshift authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://wakeshift.ai/docs/http-api#authentication\ndocs: https://wakeshift.ai/docs/http-api#authentication\nschemes:\n- name: signed-assertion\n  type: http\n  scheme: bearer\n  bearerFormat: JWS (EdDSA, typ app+jwt)\n  description: 'The app key is an Ed25519 private key that is never sent; each request carries Authorization: Bearer <assertion>, a compact JWS with header {\"alg\":\"EdDSA\",\"typ\":\"app+jwt\",\"kid\"} and claims iss/sub (app ID or kid), aud https://app.wakeshift.ai/api/apps, iat, exp = iat + 120, jti. Assertions that expired, live longer than 5 minutes, are issued more than a minute in the future, lack jti, or reuse one are refused.'\n- name: publish-url-signing\n  type: webhook-signature\n  description: Publish URLs take no authentication unless a Standard Webhooks signing secret (whsec_...) is set; then only posts signed with it are accepted (401 invalid_signature otherwise).\n\
  \  docs: https://wakeshift.ai/docs/publish-urls#signed-webhooks\nkey_format: 50 characters, no _, base58 encoding of a 32-byte Ed25519 seed plus a CRC32\nenv_var: WAKESHIFT_KEY\n"
source_yaml_url: https://artifacts.apis.io/wakeshift/authentication/wakeshift-authentication.yml
summary_line: 2 schemes
tags:
- AI Agents
- MCP
- MCP Events
- Event Delivery
- Webhook
- Open Source
- Developer Tools
- SDK
---
