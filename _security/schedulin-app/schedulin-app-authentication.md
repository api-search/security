---
anonymous_access: false
api_key_in: []
api_specs:
- filename: schedulin-app-analytics-api-openapi.yml
  format: yaml
  label: Schedulin Analytics API
  slug: schedulin-app-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedulin-app/openapi/schedulin-app-analytics-api-openapi.yml
- filename: schedulin-app-client-profiles-api-openapi.yml
  format: yaml
  label: Schedulin Client Profiles API
  slug: schedulin-app-client-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedulin-app/openapi/schedulin-app-client-profiles-api-openapi.yml
- filename: schedulin-app-ideas-api-openapi.yml
  format: yaml
  label: Schedulin Ideas API
  slug: schedulin-app-ideas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedulin-app/openapi/schedulin-app-ideas-api-openapi.yml
- filename: schedulin-app-media-api-openapi.yml
  format: yaml
  label: Schedulin Media API
  slug: schedulin-app-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedulin-app/openapi/schedulin-app-media-api-openapi.yml
- filename: schedulin-app-platforms-api-openapi.yml
  format: yaml
  label: Schedulin Platforms API
  slug: schedulin-app-platforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedulin-app/openapi/schedulin-app-platforms-api-openapi.yml
- filename: schedulin-app-posts-api-openapi.yml
  format: yaml
  label: Schedulin Posts API
  slug: schedulin-app-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedulin-app/openapi/schedulin-app-posts-api-openapi.yml
- filename: schedulin-app-social-accounts-api-openapi.yml
  format: yaml
  label: Schedulin Social Accounts API
  slug: schedulin-app-social-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedulin-app/openapi/schedulin-app-social-accounts-api-openapi.yml
- filename: schedulin-app-studio-api-openapi.yml
  format: yaml
  label: Schedulin Studio API
  slug: schedulin-app-studio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedulin-app/openapi/schedulin-app-studio-api-openapi.yml
- filename: schedulin-app-tags-api-openapi.yml
  format: yaml
  label: Schedulin Tags API
  slug: schedulin-app-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedulin-app/openapi/schedulin-app-tags-api-openapi.yml
- filename: schedulin-app-webhooks-api-openapi.yml
  format: yaml
  label: Schedulin Webhooks API
  slug: schedulin-app-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedulin-app/openapi/schedulin-app-webhooks-api-openapi.yml
- filename: schedulin-app-workspace-api-openapi.yml
  format: yaml
  label: Schedulin Workspace API
  slug: schedulin-app-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedulin-app/openapi/schedulin-app-workspace-api-openapi.yml
auth_types: []
description: Authentication methods for Schedulin
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Schedulin Authentication
name_suffix: Authentication
oauth_flows: []
overview: Schedulin declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Schedulin
provider_slug: schedulin-app
scheme_count: 2
schemes:
- evidence: Schedulin authenticates API requests with an API key passed in the `x-api-key` header.
  header: x-api-key
  how_to_obtain: Create and revoke keys under Settings → API & Apps → Personal Keys. The key is a 64‑character random string shown once at creation.
  location: header
  name: API Key
  type: apiKey
- authorize_url: https://api.schedulin.app/oauth/authorize
  evidence: 'OAuth access token — apps acting on behalf of other users'' workspaces. Passed as `Authorization: Bearer <token>`.'
  header: Authorization
  how_to_obtain: Register an App Client under Settings → API & Apps → App Clients, then use the OAuth authorization‑code flow (or PKCE for public clients) to obtain an access token.
  location: header
  name: OAuth 2.0
  scopes:
  - posts:read
  - posts:write
  - tags:read
  - tags:write
  - social-accounts:read
  - social-accounts:write
  - media:read
  - media:write
  - analytics:read
  - ai:read
  - ai:write
  - webhooks:read
  - webhooks:write
  - org:read
  token_url: https://api.schedulin.app/oauth/token
  type: oauth2
slug: schedulin-app-authentication
source_filename: schedulin-app-authentication.yml
source_heading: Authentication Profile
source_url: https://developers.schedulin.app/guides/authentication.md
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developers.schedulin.app/guides/authentication.md\nsources:\n- https://developers.schedulin.app/guides/authentication.md\n- https://developers.schedulin.app/guides/oauth.md\n- https://developers.schedulin.app/guides/quick-start.md\ndescription: Authentication methods for Schedulin\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: Schedulin authenticates API requests with an API key passed in the `x-api-key` header.\n  location: header\n  header: x-api-key\n  how_to_obtain: Create and revoke keys under Settings → API & Apps → Personal Keys. The key is a 64‑character random string shown once at creation.\n- type: oauth2\n  name: OAuth 2.0\n  evidence: 'OAuth access token — apps acting on behalf of other users'' workspaces. Passed as `Authorization: Bearer <token>`.'\n  location: header\n  header: Authorization\n  token_url: https://api.schedulin.app/oauth/token\n  authorize_url:\
  \ https://api.schedulin.app/oauth/authorize\n  scopes:\n  - posts:read\n  - posts:write\n  - tags:read\n  - tags:write\n  - social-accounts:read\n  - social-accounts:write\n  - media:read\n  - media:write\n  - analytics:read\n  - ai:read\n  - ai:write\n  - webhooks:read\n  - webhooks:write\n  - org:read\n  how_to_obtain: Register an App Client under Settings → API & Apps → App Clients, then use the OAuth authorization‑code flow (or PKCE for public\n    clients) to obtain an access token.\ndocs: https://developers.schedulin.app/guides/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/schedulin-app/authentication/schedulin-app-authentication.yml
summary_line: 2 schemes
tags:
- Social Media Scheduling
- AI Assistant
- REST API
- Analytics
---
