---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vidmoat-com-account-api-openapi.yml
  format: yaml
  label: Vidmoat Account API
  slug: vidmoat-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidmoat-com/openapi/vidmoat-com-account-api-openapi.yml
- filename: vidmoat-com-cast-api-openapi.yml
  format: yaml
  label: Vidmoat Cast API
  slug: vidmoat-com-cast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidmoat-com/openapi/vidmoat-com-cast-api-openapi.yml
- filename: vidmoat-com-generation-api-openapi.yml
  format: yaml
  label: Vidmoat Generation API
  slug: vidmoat-com-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidmoat-com/openapi/vidmoat-com-generation-api-openapi.yml
- filename: vidmoat-com-interactive-sites-api-openapi.yml
  format: yaml
  label: Vidmoat Interactive sites API
  slug: vidmoat-com-interactive-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidmoat-com/openapi/vidmoat-com-interactive-sites-api-openapi.yml
- filename: vidmoat-com-media-api-openapi.yml
  format: yaml
  label: Vidmoat Media API
  slug: vidmoat-com-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidmoat-com/openapi/vidmoat-com-media-api-openapi.yml
- filename: vidmoat-com-plugins-api-openapi.yml
  format: yaml
  label: Vidmoat Plugins API
  slug: vidmoat-com-plugins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidmoat-com/openapi/vidmoat-com-plugins-api-openapi.yml
- filename: vidmoat-com-projects-api-openapi.yml
  format: yaml
  label: Vidmoat Projects API
  slug: vidmoat-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidmoat-com/openapi/vidmoat-com-projects-api-openapi.yml
- filename: vidmoat-com-rendering-api-openapi.yml
  format: yaml
  label: Vidmoat Rendering API
  slug: vidmoat-com-rendering-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidmoat-com/openapi/vidmoat-com-rendering-api-openapi.yml
- filename: vidmoat-com-social-agent-profiles-api-openapi.yml
  format: yaml
  label: Vidmoat Social agent profiles API
  slug: vidmoat-com-social-agent-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidmoat-com/openapi/vidmoat-com-social-agent-profiles-api-openapi.yml
- filename: vidmoat-com-speech-engine-api-openapi.yml
  format: yaml
  label: Vidmoat Speech Engine API
  slug: vidmoat-com-speech-engine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidmoat-com/openapi/vidmoat-com-speech-engine-api-openapi.yml
- filename: vidmoat-com-telegram-bot-users-api-openapi.yml
  format: yaml
  label: Vidmoat Telegram bot users API
  slug: vidmoat-com-telegram-bot-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidmoat-com/openapi/vidmoat-com-telegram-bot-users-api-openapi.yml
- filename: vidmoat-com-workspaces-api-openapi.yml
  format: yaml
  label: Vidmoat Workspaces API
  slug: vidmoat-com-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vidmoat-com/openapi/vidmoat-com-workspaces-api-openapi.yml
auth_types: []
description: Authentication schemes for Vidmoat API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Vidmoat Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vidmoat declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Vidmoat
provider_slug: vidmoat-com
scheme_count: 2
schemes:
- evidence: 'Every request carries `Authorization: Bearer <token>`.'
  header: Authorization
  how_to_obtain: Mint one in Apps; the plaintext key is shown once.
  location: header
  name: API key
  type: apiKey
- authorize_url: https://www.vidmoat.com/oauth/authorize
  evidence: Vidmoat speaks OAuth 2.0 authorization code with PKCE, plus RFC 7591 dynamic client registration.
  flows:
  - authorization_code
  how_to_obtain: Register a client in Apps (OAuth tab) to get client id and secret, then follow the OAuth authorization code flow.
  name: Vidmoat OAuth
  type: oauth2
slug: vidmoat-com-authentication
source_filename: vidmoat-com-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.vidmoat.com/developer/docs/authentication.md
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.vidmoat.com/developer/docs/authentication.md\nsources:\n- https://developer.vidmoat.com/developer/docs/authentication.md\n- https://developer.vidmoat.com/developer/docs/authentication\n- https://developer.vidmoat.com/developer/docs/scopes\n- https://developer.vidmoat.com/developer/docs/quickstart.md\ndescription: Authentication schemes for Vidmoat API\nschemes:\n- type: apiKey\n  name: API key\n  evidence: 'Every request carries `Authorization: Bearer <token>`.'\n  location: header\n  header: Authorization\n  how_to_obtain: Mint one in Apps; the plaintext key is shown once.\n- type: oauth2\n  name: Vidmoat OAuth\n  evidence: Vidmoat speaks OAuth 2.0 authorization code with PKCE, plus RFC 7591 dynamic client registration.\n  flows:\n  - authorization_code\n  authorize_url: https://www.vidmoat.com/oauth/authorize\n  how_to_obtain: Register a client in Apps (OAuth\
  \ tab) to get client id and secret, then follow the OAuth authorization code flow.\ndocs: https://developer.vidmoat.com/developer/docs/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/vidmoat-com/authentication/vidmoat-com-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Video Editing
- Software-as-a-Service
- Automation
- Media
---
