---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: layernote Authentication
name_suffix: Authentication
oauth_flows: []
overview: layernote declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: layernote
provider_slug: layernote-io
scheme_count: 3
schemes:
- applies_to: https://app.layernote.io/mcp
  authorization_url: https://app.layernote.io/oauth/authorize
  evidence: https://app.layernote.io/.well-known/oauth-authorization-server
  flow: authorizationCode
  name: oauth2-mcp-connector
  pkce: S256
  registration_url: https://app.layernote.io/api/oauth/register
  revocation_url: https://app.layernote.io/api/oauth/revoke
  scopes:
  - feedback
  - offline_access
  token_endpoint_auth_methods:
  - none
  token_url: https://app.layernote.io/api/oauth/token
  type: oauth2
- applies_to: '@layernote/mcp (stdio)'
  env_var: LAYERNOTE_TOKEN
  evidence: https://layernote.io/docs/ai-access
  name: mcp-personal-token
  note: Created under Settings, AI access; shown once; one workspace per token; stored hashed; revocable.
  scheme: bearer
  token_prefix: mcp_
  type: http
- algorithm: HMAC-SHA256, base64
  direction: outbound
  evidence: https://layernote.io/docs/integrations/webhooks
  headers:
  - webhook-id
  - webhook-timestamp
  - webhook-signature
  name: webhook-signature
  secret_prefix: whsec_
  standard: Standard Webhooks
  type: hmac
slug: layernote-io-authentication
source_filename: layernote-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://layernote.io/docs/ai-access\n- https://app.layernote.io/.well-known/oauth-authorization-server\n- https://layernote.io/docs/integrations/webhooks\ndocs: https://layernote.io/docs/ai-access\nschemes:\n- name: oauth2-mcp-connector\n  type: oauth2\n  flow: authorizationCode\n  authorization_url: https://app.layernote.io/oauth/authorize\n  token_url: https://app.layernote.io/api/oauth/token\n  registration_url: https://app.layernote.io/api/oauth/register\n  revocation_url: https://app.layernote.io/api/oauth/revoke\n  pkce: S256\n  token_endpoint_auth_methods:\n  - none\n  scopes:\n  - feedback\n  - offline_access\n  applies_to: https://app.layernote.io/mcp\n  evidence: https://app.layernote.io/.well-known/oauth-authorization-server\n- name: mcp-personal-token\n  type: http\n  scheme: bearer\n  token_prefix: mcp_\n  env_var: LAYERNOTE_TOKEN\n  applies_to: '@layernote/mcp (stdio)'\n  note: Created under Settings, AI access;\
  \ shown once; one workspace per token; stored hashed; revocable.\n  evidence: https://layernote.io/docs/ai-access\n- name: webhook-signature\n  type: hmac\n  direction: outbound\n  standard: Standard Webhooks\n  headers:\n  - webhook-id\n  - webhook-timestamp\n  - webhook-signature\n  algorithm: HMAC-SHA256, base64\n  secret_prefix: whsec_\n  evidence: https://layernote.io/docs/integrations/webhooks\nsummary: MCP access by OAuth 2 (Claude URL connector) or by a personal mcp_ token for coding agents; outbound webhooks\n  signed the Standard Webhooks way.\n"
source_yaml_url: https://artifacts.apis.io/layernote-io/authentication/layernote-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Annotation
- Design Feedback
- Website Feedback
- Collaboration
- MCP
- Webhook
- Agencies
---
