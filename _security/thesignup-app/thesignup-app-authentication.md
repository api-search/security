---
anonymous_access: false
api_key_in: []
api_specs:
- filename: thesignup-app-account-api-openapi.yml
  format: yaml
  label: The Sign Up App Account API
  slug: thesignup-app-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thesignup-app/openapi/thesignup-app-account-api-openapi.yml
- filename: thesignup-app-ai-api-openapi.yml
  format: yaml
  label: The Sign Up App AI API
  slug: thesignup-app-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thesignup-app/openapi/thesignup-app-ai-api-openapi.yml
- filename: thesignup-app-audit-log-api-openapi.yml
  format: yaml
  label: The Sign Up App Audit log API
  slug: thesignup-app-audit-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thesignup-app/openapi/thesignup-app-audit-log-api-openapi.yml
- filename: thesignup-app-connected-agents-api-openapi.yml
  format: yaml
  label: The Sign Up App Connected agents API
  slug: thesignup-app-connected-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thesignup-app/openapi/thesignup-app-connected-agents-api-openapi.yml
- filename: thesignup-app-days-api-openapi.yml
  format: yaml
  label: The Sign Up App Days API
  slug: thesignup-app-days-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thesignup-app/openapi/thesignup-app-days-api-openapi.yml
- filename: thesignup-app-items-api-openapi.yml
  format: yaml
  label: The Sign Up App Items API
  slug: thesignup-app-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thesignup-app/openapi/thesignup-app-items-api-openapi.yml
- filename: thesignup-app-participants-api-openapi.yml
  format: yaml
  label: The Sign Up App Participants API
  slug: thesignup-app-participants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thesignup-app/openapi/thesignup-app-participants-api-openapi.yml
- filename: thesignup-app-signups-api-openapi.yml
  format: yaml
  label: The Sign Up App Signups API
  slug: thesignup-app-signups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thesignup-app/openapi/thesignup-app-signups-api-openapi.yml
- filename: thesignup-app-slots-api-openapi.yml
  format: yaml
  label: The Sign Up App Slots API
  slug: thesignup-app-slots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thesignup-app/openapi/thesignup-app-slots-api-openapi.yml
- filename: thesignup-app-webhooks-api-openapi.yml
  format: yaml
  label: The Sign Up App Webhooks API
  slug: thesignup-app-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thesignup-app/openapi/thesignup-app-webhooks-api-openapi.yml
auth_types: []
description: Authentication methods for The Sign Up App
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: The Sign Up App Authentication
name_suffix: Authentication
oauth_flows: []
overview: The Sign Up App declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: The Sign Up App
provider_slug: thesignup-app
scheme_count: 2
schemes:
- evidence: 'Authorization : Bearer sgn_live_a2f9_…'
  header: Authorization
  how_to_obtain: Generate one via Account → Settings → API keys → New key. The key is shown only once.
  location: header
  name: Authorization
  type: http-bearer
- authorize_url: https://thesignup.app/oauth/authorize
  evidence: OAuth lets a third‑party app — including an MCP‑speaking AI agent — act on behalf of a thesignup user, with the user's explicit consent and only the scopes they approve.
  flows:
  - authorization_code
  - device_code
  - refresh_token
  how_to_obtain: Register an app via POST https://thesignup.app/oauth/register (dynamic client registration) or create a client in the dashboard.
  name: OAuth 2.0
  scopes:
  - signups:read
  - signups:write
  - participants:read
  - participants:write
  - register:write
  - analytics:read
  - ai:draft
  - reminders:send
  type: oauth2
slug: thesignup-app-authentication
source_filename: thesignup-app-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.thesignup.app/docs/auth/api-keys
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.thesignup.app/docs/auth/api-keys\nsources:\n- https://docs.thesignup.app/docs/auth/api-keys\n- https://docs.thesignup.app/docs/auth/oauth\n- https://docs.thesignup.app/docs/api/me/get\n- https://docs.thesignup.app/docs/api/webhooks/id/rotate/post\ndescription: Authentication methods for The Sign Up App\nschemes:\n- type: http-bearer\n  name: Authorization\n  evidence: 'Authorization : Bearer sgn_live_a2f9_…'\n  location: header\n  header: Authorization\n  how_to_obtain: Generate one via Account → Settings → API keys → New key. The key is shown only once.\n- type: oauth2\n  name: OAuth 2.0\n  evidence: OAuth lets a third‑party app — including an MCP‑speaking AI agent — act on behalf of a thesignup user, with the user's explicit consent\n    and only the scopes they approve.\n  flows:\n  - authorization_code\n  - device_code\n  - refresh_token\n  authorize_url: https://thesignup.app/oauth/authorize\n\
  \  scopes:\n  - signups:read\n  - signups:write\n  - participants:read\n  - participants:write\n  - register:write\n  - analytics:read\n  - ai:draft\n  - reminders:send\n  how_to_obtain: Register an app via POST https://thesignup.app/oauth/register (dynamic client registration) or create a client in the dashboard.\ndocs: https://docs.thesignup.app/docs/auth/api-keys\n"
source_yaml_url: https://artifacts.apis.io/thesignup-app/authentication/thesignup-app-authentication.yml
summary_line: 2 schemes
tags:
- Event Signup
- Community
- Free Tier
- Education
---
