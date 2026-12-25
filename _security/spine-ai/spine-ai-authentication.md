---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: spine-ai-canvas-api-openapi.yml
  format: yaml
  label: Spine AI Canvas API
  slug: spine-ai-canvas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spine-ai/openapi/spine-ai-canvas-api-openapi.yml
- filename: spine-ai-runs-api-openapi.yml
  format: yaml
  label: Spine AI Runs API
  slug: spine-ai-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spine-ai/openapi/spine-ai-runs-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Spine AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Spine AI secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Spine AI
provider_slug: spine-ai
scheme_count: 1
schemes:
- description: All Spine API endpoints authenticate via the `X-API-KEY` header. Keys are created at https://platform.getspine.ai/keys in the developer portal, shown only once, and can be rotated or revoked from the same page.
  in: header
  key_prefix: sk_spine_
  name: apiKey
  parameter: X-API-KEY
  sources:
  - openapi/spine-ai-openapi.yml
  - https://docs.getspine.ai/api-reference/authentication.md
  type: apiKey
slug: spine-ai-authentication
source_filename: spine-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.getspine.ai/api-reference/authentication.md\ndocs: https://docs.getspine.ai/api-reference/authentication\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: X-API-KEY\n  key_prefix: sk_spine_\n  description: All Spine API endpoints authenticate via the `X-API-KEY` header. Keys are created at https://platform.getspine.ai/keys in the developer portal, shown only once, and can be rotated or revoked from the same page.\n  sources:\n  - openapi/spine-ai-openapi.yml\n  - https://docs.getspine.ai/api-reference/authentication.md\nkey_management:\n  issue: https://platform.getspine.ai/keys\n  rotation: Keys can be rotated or revoked from the same page.\n  shown_once: true\nwebhook_signing:\n  header: Spine-Signature\n  scheme: HMAC-SHA256 over \"{t}.{raw_body}\", header format t={unix_ts},v1={hex}\n  secret_prefix: whsec_\n  docs: https://docs.getspine.ai/api-reference/concepts/webhooks\n\
  oauth: false\nnote: No OAuth or scopes are documented; scopes/ is not applicable.\n"
source_yaml_url: https://artifacts.apis.io/spine-ai/authentication/spine-ai-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Artificial Intelligence
- AI Agents
- Multi-Agent Systems
- Deep Research
- Workflow Automation
- Document Generation
---
