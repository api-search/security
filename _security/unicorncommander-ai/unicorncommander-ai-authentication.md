---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Unicorn Commander Authentication
name_suffix: Authentication
oauth_flows: []
overview: Unicorn Commander declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Unicorn Commander
provider_slug: unicorncommander-ai
scheme_count: 2
schemes:
- applies_to: all seven hosted MCP servers
  authorization_server_metadata: https://auth.unicorncommander.ai/realms/uchub/.well-known/openid-configuration
  bearer_methods:
  - header
  discovery: RFC 9728 Protected Resource Metadata served by each app; 401 responses carry WWW-Authenticate resource_metadata
  dynamic_client_registration: https://auth.unicorncommander.ai/realms/uchub/clients-registrations/openid-connect
  flavor: OAuth 2.1 via Keycloak
  issuer: https://auth.unicorncommander.ai/realms/uchub
  name: oauth2
  pkce:
  - plain
  - S256
  type: oauth2
- description: 'Per-app tokens created in each app Settings (Project-Ops and Customer-Ops "API tokens", Meeting-Ops "Personal access tokens", Email-Ops "Agent tokens" with scopes and mailboxes), sent as Authorization: Bearer <token>.'
  name: bearerToken
  scheme: bearer
  source: https://unicorncommander.ai/platform/bring-your-own-ai/
  type: http
slug: unicorncommander-ai-authentication
source_filename: unicorncommander-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://unicorncommander.ai/platform/bring-your-own-ai/; https://accounting-ops.unicorncommander.ai/.well-known/oauth-protected-resource; https://auth.unicorncommander.ai/realms/uchub/.well-known/openid-configuration\ndocs: https://unicorncommander.ai/platform/bring-your-own-ai/\nschemes:\n- name: oauth2\n  type: oauth2\n  flavor: OAuth 2.1 via Keycloak\n  issuer: https://auth.unicorncommander.ai/realms/uchub\n  authorization_server_metadata: https://auth.unicorncommander.ai/realms/uchub/.well-known/openid-configuration\n  pkce:\n  - plain\n  - S256\n  dynamic_client_registration: https://auth.unicorncommander.ai/realms/uchub/clients-registrations/openid-connect\n  bearer_methods:\n  - header\n  discovery: RFC 9728 Protected Resource Metadata served by each app; 401 responses carry WWW-Authenticate resource_metadata\n  applies_to: all seven hosted MCP servers\n- name: bearerToken\n  type: http\n  scheme: bearer\n  description:\
  \ 'Per-app tokens created in each app Settings (Project-Ops and Customer-Ops \"API tokens\", Meeting-Ops \"Personal access tokens\", Email-Ops \"Agent tokens\" with scopes and mailboxes), sent as\n    Authorization: Bearer <token>.'\n  source: https://unicorncommander.ai/platform/bring-your-own-ai/\n"
source_yaml_url: https://artifacts.apis.io/unicorncommander-ai/authentication/unicorncommander-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Accounting
- AI Agents
- MCP
- Open Source
- Project Management
- CRM
- Email
- Meetings
- Tax
---
