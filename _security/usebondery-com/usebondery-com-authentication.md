---
anonymous_access: false
api_key_in: []
api_specs:
- filename: usebondery-com-auth-api-openapi.yml
  format: yaml
  label: Bondery Auth API
  slug: usebondery-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebondery-com/openapi/usebondery-com-auth-api-openapi.yml
- filename: usebondery-com-chat-api-openapi.yml
  format: yaml
  label: Bondery Chat API
  slug: usebondery-com-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebondery-com/openapi/usebondery-com-chat-api-openapi.yml
- filename: usebondery-com-contacts-api-openapi.yml
  format: yaml
  label: Bondery Contacts API
  slug: usebondery-com-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebondery-com/openapi/usebondery-com-contacts-api-openapi.yml
- filename: usebondery-com-extension-api-openapi.yml
  format: yaml
  label: Bondery Extension API
  slug: usebondery-com-extension-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebondery-com/openapi/usebondery-com-extension-api-openapi.yml
- filename: usebondery-com-geocode-api-openapi.yml
  format: yaml
  label: Bondery Geocode API
  slug: usebondery-com-geocode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebondery-com/openapi/usebondery-com-geocode-api-openapi.yml
- filename: usebondery-com-groups-api-openapi.yml
  format: yaml
  label: Bondery Groups API
  slug: usebondery-com-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebondery-com/openapi/usebondery-com-groups-api-openapi.yml
- filename: usebondery-com-health-api-openapi.yml
  format: yaml
  label: Bondery Health API
  slug: usebondery-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebondery-com/openapi/usebondery-com-health-api-openapi.yml
- filename: usebondery-com-import-api-openapi.yml
  format: yaml
  label: Bondery Import API
  slug: usebondery-com-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebondery-com/openapi/usebondery-com-import-api-openapi.yml
- filename: usebondery-com-interactions-api-openapi.yml
  format: yaml
  label: Bondery Interactions API
  slug: usebondery-com-interactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebondery-com/openapi/usebondery-com-interactions-api-openapi.yml
- filename: usebondery-com-me-api-openapi.yml
  format: yaml
  label: Bondery Me API
  slug: usebondery-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebondery-com/openapi/usebondery-com-me-api-openapi.yml
- filename: usebondery-com-mobile-api-openapi.yml
  format: yaml
  label: Bondery Mobile API
  slug: usebondery-com-mobile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebondery-com/openapi/usebondery-com-mobile-api-openapi.yml
- filename: usebondery-com-share-api-openapi.yml
  format: yaml
  label: Bondery Share API
  slug: usebondery-com-share-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebondery-com/openapi/usebondery-com-share-api-openapi.yml
- filename: usebondery-com-subscriptions-api-openapi.yml
  format: yaml
  label: Bondery Subscriptions API
  slug: usebondery-com-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebondery-com/openapi/usebondery-com-subscriptions-api-openapi.yml
- filename: usebondery-com-sync-api-openapi.yml
  format: yaml
  label: Bondery Sync API
  slug: usebondery-com-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebondery-com/openapi/usebondery-com-sync-api-openapi.yml
- filename: usebondery-com-tags-api-openapi.yml
  format: yaml
  label: Bondery Tags API
  slug: usebondery-com-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebondery-com/openapi/usebondery-com-tags-api-openapi.yml
- filename: usebondery-com-webhooks-api-openapi.yml
  format: yaml
  label: Bondery Webhooks API
  slug: usebondery-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usebondery-com/openapi/usebondery-com-webhooks-api-openapi.yml
auth_types: []
description: Authentication schemes for Bondery API
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Bondery Authentication
name_suffix: Authentication
oauth_flows: []
overview: Bondery declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Bondery
provider_slug: usebondery-com
scheme_count: 3
schemes:
- evidence: A key starts with bondery_key_ . Send it as a bearer token on every request.
  header: Authorization
  how_to_obtain: Create a key in Settings → API keys and copy the full key.
  location: header
  name: API key
  type: http-bearer
- evidence: Send it as a bearer token
  header: Authorization
  how_to_obtain: Sign in through the app to receive an OAuth access token with the api:access scope.
  location: header
  name: Session token
  type: http-bearer
- evidence: AI assistants do not use either credential above. They connect to POST /mcp with OAuth 2.1 and PKCE , and they receive the mcp:read and mcp:write scopes.
  how_to_obtain: Connect a client, pick a consent level, and revoke access in Settings → AI assistants.
  name: MCP
  scopes:
  - mcp:read
  - mcp:write
  type: oauth2
slug: usebondery-com-authentication
source_filename: usebondery-com-authentication.yml
source_heading: Authentication Profile
source_url: https://usebondery.com/docs/api/authentication
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://usebondery.com/docs/api/authentication\nsources:\n- https://usebondery.com/docs/api/authentication\n- https://usebondery.com/docs/api/api-reference/oauth-providers/get.md\n- https://usebondery.com/docs/api/api-reference/me/api-keys/get\n- https://usebondery.com/docs/api/api-reference/me/api-keys/post\ndescription: Authentication schemes for Bondery API\nschemes:\n- type: http-bearer\n  name: API key\n  evidence: A key starts with bondery_key_ . Send it as a bearer token on every request.\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key in Settings → API keys and copy the full key.\n- type: http-bearer\n  name: Session token\n  evidence: Send it as a bearer token\n  location: header\n  header: Authorization\n  how_to_obtain: Sign in through the app to receive an OAuth access token with the api:access scope.\n- type: oauth2\n  name: MCP\n  evidence:\
  \ AI assistants do not use either credential above. They connect to POST /mcp with OAuth 2.1 and PKCE , and they receive the mcp:read\n    and mcp:write scopes.\n  scopes:\n  - mcp:read\n  - mcp:write\n  how_to_obtain: Connect a client, pick a consent level, and revoke access in Settings → AI assistants.\ndocs: https://usebondery.com/docs/api/authentication\n"
source_yaml_url: https://artifacts.apis.io/usebondery-com/authentication/usebondery-com-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Open Source
- Personal CRM
- Relationship Management
- Productivity
---
