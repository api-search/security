---
anonymous_access: false
api_key_in: []
api_specs:
- filename: fluxmail-ai-cloud-openapi-generated.yml
  format: yaml
  label: Fluxmail Cloud REST API
  slug: fluxmail-cloud-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxmail-ai/openapi/_ae-authored/fluxmail-ai-cloud-openapi-generated.yml
- filename: fluxmail-ai-self-hosted-openapi-generated.yml
  format: yaml
  label: Fluxmail Self-Hosted REST API
  slug: fluxmail-self-hosted-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxmail-ai/openapi/_ae-authored/fluxmail-ai-self-hosted-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 5
method: searched
name: Fluxmail Authentication
name_suffix: Authentication
oauth_flows: []
overview: Fluxmail declares 5 security scheme(s) across its OpenAPI definitions.
provider_name: Fluxmail
provider_slug: fluxmail-ai
scheme_count: 5
schemes:
- applies_to: Fluxmail Cloud MCP Server
  authorization_server: https://cloud.fluxmail.ai/api/auth
  dynamic_client_registration: true
  flow: authorizationCode
  name: cloud-mcp-oauth
  pkce: true
  resource: https://cloud.fluxmail.ai/mcp
  scopes:
  - mail.read
  - mail.drafts
  - mail.organize
  - mail.trash
  - mail.send
  - offline_access
  token_lifetime: 1 hour
  type: oauth2
- applies_to: Fluxmail Cloud REST API
  header: 'Authorization: Bearer $FLUXMAIL_CLOUD_AGENT_KEY'
  lifetime: 90 days by default; choose 7, 30, 90, or 365 days, or Never
  name: cloud-agent-key
  scheme: bearer
  type: http
- applies_to: Fluxmail Self-Hosted REST API and HTTP MCP
  header: 'Authorization: Bearer fmk_...'
  name: self-hosted-api-key
  prefix: fmk_
  scheme: bearer
  type: http
- applies_to: Fluxmail Self-Hosted REST API (member session used by the CLI)
  name: self-hosted-session
  prefix: fms_
  scheme: bearer
  type: http
- applies_to: Fluxmail Self-Hosted HTTP MCP (offered when the public URL uses HTTPS or loopback)
  dynamic_client_registration: true
  flow: authorizationCode
  name: self-hosted-mcp-oauth
  token_lifetime: 15 minutes, refreshed automatically
  type: oauth2
slug: fluxmail-ai-authentication
source_filename: fluxmail-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://fluxmail.ai/docs/cloud/mcp\n- https://fluxmail.ai/docs/cloud/rest-api\n- https://fluxmail.ai/docs/authentication-and-instances\n- https://fluxmail.ai/security\n- https://cloud.fluxmail.ai/.well-known/oauth-protected-resource\ndocs: https://fluxmail.ai/docs/authentication-and-instances\nsummary: Fluxmail Cloud MCP uses OAuth 2.1 with PKCE and dynamic client registration (access tokens expire after one hour); the Cloud REST interface uses a Cloud agent key as a Bearer token (keys shown once, stored as SHA-256 hashes, 7/30/90/365 days or never). Self-hosted HTTP MCP accepts OAuth access tokens and fmk_ API keys; self-hosted REST accepts an fmk_ API key or the fms_ member session used by the CLI, not OAuth tokens.\nschemes:\n- name: cloud-mcp-oauth\n  type: oauth2\n  flow: authorizationCode\n  pkce: true\n  dynamic_client_registration: true\n  authorization_server: https://cloud.fluxmail.ai/api/auth\n  resource: https://cloud.fluxmail.ai/mcp\n\
  \  scopes:\n  - mail.read\n  - mail.drafts\n  - mail.organize\n  - mail.trash\n  - mail.send\n  - offline_access\n  token_lifetime: 1 hour\n  applies_to: Fluxmail Cloud MCP Server\n- name: cloud-agent-key\n  type: http\n  scheme: bearer\n  header: 'Authorization: Bearer $FLUXMAIL_CLOUD_AGENT_KEY'\n  applies_to: Fluxmail Cloud REST API\n  lifetime: 90 days by default; choose 7, 30, 90, or 365 days, or Never\n- name: self-hosted-api-key\n  type: http\n  scheme: bearer\n  prefix: fmk_\n  header: 'Authorization: Bearer fmk_...'\n  applies_to: Fluxmail Self-Hosted REST API and HTTP MCP\n- name: self-hosted-session\n  type: http\n  scheme: bearer\n  prefix: fms_\n  applies_to: Fluxmail Self-Hosted REST API (member session used by the CLI)\n- name: self-hosted-mcp-oauth\n  type: oauth2\n  flow: authorizationCode\n  dynamic_client_registration: true\n  token_lifetime: 15 minutes, refreshed automatically\n  applies_to: Fluxmail Self-Hosted HTTP MCP (offered when the public URL uses HTTPS or loopback)\n"
source_yaml_url: https://artifacts.apis.io/fluxmail-ai/authentication/fluxmail-ai-authentication.yml
summary_line: 5 schemes
tags:
- Company
- Email
- MCP
- AI Agents
- Gmail
- Outlook
- IMAP
- Self-Hosted
- Productivity
---
