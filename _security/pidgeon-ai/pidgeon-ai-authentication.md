---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pidgeon-ai-auth-api-openapi.yml
  format: yaml
  label: Pidgeon Auth API
  slug: pidgeon-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pidgeon-ai/openapi/pidgeon-ai-auth-api-openapi.yml
- filename: pidgeon-ai-bouncer-api-openapi.yml
  format: yaml
  label: Pidgeon Bouncer API
  slug: pidgeon-ai-bouncer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pidgeon-ai/openapi/pidgeon-ai-bouncer-api-openapi.yml
- filename: pidgeon-ai-email-api-openapi.yml
  format: yaml
  label: Pidgeon Email API
  slug: pidgeon-ai-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pidgeon-ai/openapi/pidgeon-ai-email-api-openapi.yml
- filename: pidgeon-ai-passport-api-openapi.yml
  format: yaml
  label: Pidgeon Passport API
  slug: pidgeon-ai-passport-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pidgeon-ai/openapi/pidgeon-ai-passport-api-openapi.yml
- filename: pidgeon-ai-platform-api-openapi.yml
  format: yaml
  label: Pidgeon Platform API
  slug: pidgeon-ai-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pidgeon-ai/openapi/pidgeon-ai-platform-api-openapi.yml
auth_types: []
description: Authentication methods for Pidgeon API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Pidgeon Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pidgeon declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Pidgeon
provider_slug: pidgeon-ai
scheme_count: 2
schemes:
- evidence: Send it as a bearer token, from a server, never from a browser or an app.
  header: Authorization
  how_to_obtain: Make a key in the dashboard, under **API keys** in the menu.
  location: header
  name: API key
  type: http-bearer
- authorize_url: https://pidgeon.ai/oauth/authorize
  evidence: An app can ask a person for access instead of an API key, by the authorization code flow with PKCE.
  header: Authorization
  how_to_obtain: Register your site (in the dashboard or by API) to get a client id and secret.
  location: header
  name: OAuth app
  scopes:
  - read
  - draft
  - send
  - admin
  token_url: https://pidgeon.ai/oauth/token
  type: oauth2
slug: pidgeon-ai-authentication
source_filename: pidgeon-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://pidgeon.ai/docs/api-keys.md
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://pidgeon.ai/docs/api-keys.md\nsources:\n- https://pidgeon.ai/docs/api-keys.md\n- https://pidgeon.ai/docs/api-keys\n- https://pidgeon.ai/docs/auth.md\n- https://pidgeon.ai/docs/auth-people.md\ndescription: Authentication methods for Pidgeon API\nschemes:\n- type: http-bearer\n  name: API key\n  evidence: Send it as a bearer token, from a server, never from a browser or an app.\n  location: header\n  header: Authorization\n  how_to_obtain: Make a key in the dashboard, under **API keys** in the menu.\n- type: oauth2\n  name: OAuth app\n  evidence: An app can ask a person for access instead of an API key, by the authorization code flow with PKCE.\n  location: header\n  header: Authorization\n  token_url: https://pidgeon.ai/oauth/token\n  authorize_url: https://pidgeon.ai/oauth/authorize\n  scopes:\n  - read\n  - draft\n  - send\n  - admin\n  how_to_obtain: Register your site\
  \ (in the dashboard or by API) to get a client id and secret.\ndocs: https://pidgeon.ai/docs/api-keys.md\n"
source_yaml_url: https://artifacts.apis.io/pidgeon-ai/authentication/pidgeon-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Email
- Inbox
- Platform
---
