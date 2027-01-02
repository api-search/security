---
anonymous_access: false
api_key_in: []
api_specs:
- filename: chbt-io-openapi-generated.yml
  format: yaml
  label: ЧБТ Public API
  slug: chbt-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chbt-io/openapi/_ae-authored/chbt-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: ЧБТ — чат-боты Authentication
name_suffix: Authentication
oauth_flows: []
overview: ЧБТ — чат-боты declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: ЧБТ — чат-боты
provider_slug: chbt-io
scheme_count: 3
schemes:
- applies_to: Public API https://app.chbt.io/api/v1 and MCP https://app.chbt.io/mcp
  description: Project API token issued by a bot owner or administrator under «Интеграции и API» → «Токены API»; shown once (only a fingerprint is stored), scoped to one bot, accepted only in the Authorization header. Lost tokens cannot be recovered — issue a new one and revoke the old.
  name: bearer
  permissions:
  - 'Диалоги: запись'
  scheme: bearer
  token_prefix: chbt_
  type: http
- applies_to: MCP https://app.chbt.io/mcp
  description: Owner logs in, selects projects and presses «Разрешить»; revocable under «Аккаунт» → «Подключённые ИИ».
  flows:
    authorizationCode:
      authorizationUrl: https://app.chbt.io/oauth/authorize
      refreshUrl: https://app.chbt.io/oauth/token
      scopes:
        mcp:read: read (default)
        mcp:write: actions (drafting replies, editing scenarios)
        offline_access: refresh tokens
      tokenUrl: https://app.chbt.io/oauth/token
  name: mcp_oauth
  pkce: S256
  registration_endpoint: https://app.chbt.io/oauth/register
  revocation_endpoint: https://app.chbt.io/oauth/revoke
  type: oauth2
- applies_to: POST https://app.chbt.io/webhook/inbound/<bot id>/<path>
  description: Per-trigger secret; requests without the right token get 401.
  docs: https://chbt.io/help/webhooks
  in: query or header
  name: inbound_webhook_token
  parameter: token / X-Webhook-Token
  type: apiKey
slug: chbt-io-authentication
source_filename: chbt-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://chbt.io/help/api\n- https://chbt.io/help/mcp\n- https://app.chbt.io/.well-known/oauth-authorization-server\ndocs: https://chbt.io/help/api\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  applies_to: Public API https://app.chbt.io/api/v1 and MCP https://app.chbt.io/mcp\n  description: Project API token issued by a bot owner or administrator under «Интеграции и API» → «Токены API»; shown once (only a fingerprint is stored), scoped to one bot, accepted only in the Authorization header. Lost tokens cannot be recovered — issue a new one and revoke the old.\n  token_prefix: chbt_\n  permissions:\n  - 'Диалоги: запись'\n- name: mcp_oauth\n  type: oauth2\n  applies_to: MCP https://app.chbt.io/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://app.chbt.io/oauth/authorize\n      tokenUrl: https://app.chbt.io/oauth/token\n      refreshUrl: https://app.chbt.io/oauth/token\n      scopes:\n   \
  \     mcp:read: read (default)\n        mcp:write: actions (drafting replies, editing scenarios)\n        offline_access: refresh tokens\n  pkce: S256\n  registration_endpoint: https://app.chbt.io/oauth/register\n  revocation_endpoint: https://app.chbt.io/oauth/revoke\n  description: Owner logs in, selects projects and presses «Разрешить»; revocable under «Аккаунт» → «Подключённые ИИ».\n- name: inbound_webhook_token\n  type: apiKey\n  in: query or header\n  parameter: token / X-Webhook-Token\n  applies_to: POST https://app.chbt.io/webhook/inbound/<bot id>/<path>\n  description: Per-trigger secret; requests without the right token get 401.\n  docs: https://chbt.io/help/webhooks\n"
source_yaml_url: https://artifacts.apis.io/chbt-io/authentication/chbt-io-authentication.yml
summary_line: 3 schemes
tags:
- Chatbots
- Conversational AI
- Messaging
- Telegram
- Customer Service
- Help Desk
- MCP
- Webhook
- No-Code
- Russia
---
