---
anonymous_access: false
api_key_in: []
api_specs:
- filename: docreel-io-openapi-generated.yml
  format: yaml
  label: Docreel REST API
  slug: docreel-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docreel-io/openapi/_ae-authored/docreel-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Docreel Authentication
name_suffix: Authentication
oauth_flows: []
overview: Docreel declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Docreel
provider_slug: docreel-io
scheme_count: 4
schemes:
- docs: https://docs.docreel.io/api
  format: dr_live_ project API key
  header: Authorization
  name: bearerAuth
  scheme: bearer
  type: http
- docs: https://docs.docreel.io/api
  header: X-API-Key
  in: header
  name: apiKeyHeader
  type: apiKey
- docs: https://docs.docreel.io/deploy-hook
  name: deployHookToken
  note: POST https://app.docreel.io/api/hooks/HOOK_TOKEN; the token in the URL is the secret.
  type: url-token
- docs: https://docs.docreel.io/webhooks
  header: Docreel-Signature
  name: webhookSignature
  note: t=<unix seconds>,v1=<hex>, over timestamp.rawBody, keyed with whsec_ secret; reject events older than five minutes.
  type: hmac-sha256
slug: docreel-io-authentication
source_filename: docreel-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://docs.docreel.io/api\ndocs: https://docs.docreel.io/api\nsummary: Project API keys (dr_live_ prefix), created on the project's API & MCP page and shown once, sent as a bearer\n  token or X-API-Key; one key sees one project. The deploy hook authenticates by a secret token in its URL. Webhooks\n  are signed with HMAC-SHA256 (whsec_ secret). No OAuth (the MCP docs say OAuth is not offered yet).\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  format: dr_live_ project API key\n  header: Authorization\n  docs: https://docs.docreel.io/api\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  header: X-API-Key\n  docs: https://docs.docreel.io/api\n- name: deployHookToken\n  type: url-token\n  note: POST https://app.docreel.io/api/hooks/HOOK_TOKEN; the token in the URL is the secret.\n  docs: https://docs.docreel.io/deploy-hook\n- name: webhookSignature\n  type: hmac-sha256\n  header: Docreel-Signature\n  note:\
  \ t=<unix seconds>,v1=<hex>, over timestamp.rawBody, keyed with whsec_ secret; reject events older than five\n    minutes.\n  docs: https://docs.docreel.io/webhooks\n"
source_yaml_url: https://artifacts.apis.io/docreel-io/authentication/docreel-io-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Documentation
- Help Center
- Video
- Screenshots
- Automation
- MCP
- Developer Tools
---
