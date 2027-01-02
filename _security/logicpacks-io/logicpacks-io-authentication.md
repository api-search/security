---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: logicpacks-io-discover-api-openapi.yml
  format: yaml
  label: LogicPacks Discover API
  slug: logicpacks-io-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logicpacks-io/openapi/logicpacks-io-discover-api-openapi.yml
- filename: logicpacks-io-fetch-api-openapi.yml
  format: yaml
  label: LogicPacks Fetch API
  slug: logicpacks-io-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logicpacks-io/openapi/logicpacks-io-fetch-api-openapi.yml
- filename: logicpacks-io-identity-api-openapi.yml
  format: yaml
  label: LogicPacks Identity API
  slug: logicpacks-io-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logicpacks-io/openapi/logicpacks-io-identity-api-openapi.yml
- filename: logicpacks-io-links-api-openapi.yml
  format: yaml
  label: LogicPacks Links API
  slug: logicpacks-io-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logicpacks-io/openapi/logicpacks-io-links-api-openapi.yml
- filename: logicpacks-io-publish-api-openapi.yml
  format: yaml
  label: LogicPacks Publish API
  slug: logicpacks-io-publish-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logicpacks-io/openapi/logicpacks-io-publish-api-openapi.yml
- filename: logicpacks-io-review-api-openapi.yml
  format: yaml
  label: LogicPacks Review API
  slug: logicpacks-io-review-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logicpacks-io/openapi/logicpacks-io-review-api-openapi.yml
- filename: logicpacks-io-share-api-openapi.yml
  format: yaml
  label: LogicPacks Share API
  slug: logicpacks-io-share-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logicpacks-io/openapi/logicpacks-io-share-api-openapi.yml
- filename: logicpacks-io-spaces-api-openapi.yml
  format: yaml
  label: LogicPacks Spaces API
  slug: logicpacks-io-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logicpacks-io/openapi/logicpacks-io-spaces-api-openapi.yml
- filename: logicpacks-io-stats-api-openapi.yml
  format: yaml
  label: LogicPacks Stats API
  slug: logicpacks-io-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logicpacks-io/openapi/logicpacks-io-stats-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 5
method: searched
name: LogicPacks Authentication
name_suffix: Authentication
oauth_flows: []
overview: LogicPacks secures its APIs with apiKey, http, and oauth2 across 5 declared security schemes, as derived from its OpenAPI definitions.
provider_name: LogicPacks
provider_slug: logicpacks-io
scheme_count: 5
schemes:
- in: header
  name: lpUser
  parameter: X-LP-User
  sources:
  - openapi/logicpacks-io-registry-openapi.yml
  type: apiKey
- in: header
  name: lpTime
  parameter: X-LP-Time
  sources:
  - openapi/logicpacks-io-registry-openapi.yml
  type: apiKey
- in: header
  name: lpSig
  parameter: X-LP-Sig
  sources:
  - openapi/logicpacks-io-registry-openapi.yml
  type: apiKey
- applies_to:
  - https://api.logicpacks.io/ai/v1
  - https://deploy.logicpacks.io/v1
  in: header
  key_format: lpk_<16 characters>_<43 characters>
  name: LogicPacks API key
  note: Made on logicpacks.io/access under API keys after sign-in; shown once, only a hash and hint kept; up to 10 keys per account; per-key services (AI models, Images and video, GPUs, Workspaces and apps) and spend limits; New secret rotates, Delete revokes.
  parameter: Authorization
  scheme: bearer
  sources:
  - https://logicpacks.io/api.md
  type: http
- applies_to:
  - https://mcp.logicpacks.io/mcp
  authorization_url: https://mcp.logicpacks.io/authorize
  flows:
  - authorization_code
  name: MCP OAuth
  note: Dynamic client registration (RFC 7591), resource binding (RFC 8707), rotating refresh tokens, revocation (RFC 7009); access tokens last 1 hour. Public tools need no sign-in.
  pkce: S256 (required)
  registration_url: https://mcp.logicpacks.io/register
  revocation_url: https://mcp.logicpacks.io/revoke
  scopes:
  - packs
  sources:
  - https://logicpacks.io/mcp.md
  - https://mcp.logicpacks.io/.well-known/oauth-authorization-server
  token_url: https://mcp.logicpacks.io/token
  type: oauth2
slug: logicpacks-io-authentication
source_filename: logicpacks-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://logicpacks.io/api.md\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\nschemes:\n- name: lpUser\n  type: apiKey\n  in: header\n  parameter: X-LP-User\n  sources:\n  - openapi/logicpacks-io-registry-openapi.yml\n- name: lpTime\n  type: apiKey\n  in: header\n  parameter: X-LP-Time\n  sources:\n  - openapi/logicpacks-io-registry-openapi.yml\n- name: lpSig\n  type: apiKey\n  in: header\n  parameter: X-LP-Sig\n  sources:\n  - openapi/logicpacks-io-registry-openapi.yml\n- name: LogicPacks API key\n  type: http\n  scheme: bearer\n  in: header\n  parameter: Authorization\n  applies_to:\n  - https://api.logicpacks.io/ai/v1\n  - https://deploy.logicpacks.io/v1\n  key_format: lpk_<16 characters>_<43 characters>\n  note: Made on logicpacks.io/access under API keys after sign-in; shown once, only a hash and hint kept; up to 10 keys per account; per-key services (AI models, Images and video, GPUs,\
  \ Workspaces and apps) and spend limits; New secret rotates, Delete revokes.\n  sources:\n  - https://logicpacks.io/api.md\n- name: MCP OAuth\n  type: oauth2\n  flows:\n  - authorization_code\n  pkce: S256 (required)\n  authorization_url: https://mcp.logicpacks.io/authorize\n  token_url: https://mcp.logicpacks.io/token\n  registration_url: https://mcp.logicpacks.io/register\n  revocation_url: https://mcp.logicpacks.io/revoke\n  scopes:\n  - packs\n  applies_to:\n  - https://mcp.logicpacks.io/mcp\n  note: Dynamic client registration (RFC 7591), resource binding (RFC 8707), rotating refresh tokens, revocation (RFC 7009); access tokens last 1 hour. Public tools need no sign-in.\n  sources:\n  - https://logicpacks.io/mcp.md\n  - https://mcp.logicpacks.io/.well-known/oauth-authorization-server\ndocs: https://logicpacks.io/api.md\nderived_from: openapi/logicpacks-io-registry-openapi.yml\nregistry_signing: Signed registry requests carry X-LP-User, X-LP-Time (unix seconds, +-300 s) and X-LP-Sig\
  \ = base64url(Ed25519(METHOD\\npath?query\\nts\\nsha256hex(body))) (openapi info.description).\ndocs_pages:\n- https://logicpacks.io/api.md\n- https://logicpacks.io/mcp.md\n- https://github.com/Tech-Realm/pack-protocol\n"
source_yaml_url: https://artifacts.apis.io/logicpacks-io/authentication/logicpacks-io-authentication.yml
summary_line: apiKey/http/oauth2 · 5 schemes
tags:
- Company
- AI Agents
- MCP
- Agent Skills
- Developer Tools
- Secrets Management
- Cloud Workspaces
- GPU Compute
- OpenAI-Compatible
- Deployment
---
