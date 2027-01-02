---
anonymous_access: false
api_key_in: []
api_specs:
- filename: devhost-io-openapi-generated.yml
  format: yaml
  label: Devhost DNS API
  slug: devhost-dns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/devhost-io/openapi/_ae-authored/devhost-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Devhost.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: Devhost.io declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Devhost.io
provider_slug: devhost-io
scheme_count: 4
schemes:
- authorization_endpoint: https://devhost.io/portal/oauth/authorize
  flow: authorization_code
  name: oauth2-account-mcp
  note: OAuth 2.1 with PKCE and dynamic client registration; the person signs in, an agent must not try to pass the sign-in form.
  pkce: S256
  registration_endpoint: https://devhost.io/api/oauth/register
  scopes:
  - read
  - standard
  - full
  surface: https://devhost.io/api/mcp/account
  token_endpoint: https://devhost.io/api/oauth/token
  token_endpoint_auth_methods:
  - none
  type: oauth2
- header: 'Authorization: Bearer <token>'
  name: bearer-dns-api
  note: Read-only or edit tokens created under portal -> DNS -> API tokens; example prefix dh_ shown on the page.
  scheme: bearer
  surface: https://devhost.io/api/dns/client/v4
  type: http
- name: bearer-open-mcp
  note: Token returned once by signup_poll or login_poll (device-code style approval); clients without OAuth may send a key from https://devhost.io/portal/ai.
  scheme: bearer
  surface: https://devhost.io/api/mcp
  type: http
- name: cli-device-code
  note: devhost login prints a link and short code approved in the portal; token stored in OS keychain, lasts 90 days.
  surface: devhost CLI
  type: device-code
slug: devhost-io-authentication
source_filename: devhost-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://devhost.io/.well-known/oauth-authorization-server\n- https://devhost.io/.well-known/oauth-protected-resource\n- https://devhost.io/.well-known/agent-skills/manage-hosting/SKILL.md\n- https://devhost.io/dns\n- https://devhost.io/cli\n- https://devhost.io/agents/hosting.md\ndocs: https://devhost.io/agents/hosting.md\nschemes:\n- name: oauth2-account-mcp\n  type: oauth2\n  flow: authorization_code\n  pkce: S256\n  surface: https://devhost.io/api/mcp/account\n  authorization_endpoint: https://devhost.io/portal/oauth/authorize\n  token_endpoint: https://devhost.io/api/oauth/token\n  registration_endpoint: https://devhost.io/api/oauth/register\n  token_endpoint_auth_methods:\n  - none\n  scopes:\n  - read\n  - standard\n  - full\n  note: OAuth 2.1 with PKCE and dynamic client registration; the person signs in, an agent must not try to pass the sign-in form.\n- name: bearer-dns-api\n  type: http\n  scheme: bearer\n  surface:\
  \ https://devhost.io/api/dns/client/v4\n  header: 'Authorization: Bearer <token>'\n  note: Read-only or edit tokens created under portal -> DNS -> API tokens; example prefix dh_ shown on the page.\n- name: bearer-open-mcp\n  type: http\n  scheme: bearer\n  surface: https://devhost.io/api/mcp\n  note: Token returned once by signup_poll or login_poll (device-code style approval); clients without OAuth may send a key from https://devhost.io/portal/ai.\n- name: cli-device-code\n  type: device-code\n  surface: devhost CLI\n  note: devhost login prints a link and short code approved in the portal; token stored in OS keychain, lasts 90 days.\n"
source_yaml_url: https://artifacts.apis.io/devhost-io/authentication/devhost-io-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Web Hosting
- DNS
- MCP
- Email Hosting
- WordPress
- Static Sites
- AI Agents
---
