---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tiled-analytics-api-openapi.yml
  format: yaml
  label: Tiled Analytics API
  slug: tiled-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiled/openapi/tiled-analytics-api-openapi.yml
- filename: tiled-embed-api-openapi.yml
  format: yaml
  label: Tiled Embed API
  slug: tiled-embed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiled/openapi/tiled-embed-api-openapi.yml
- filename: tiled-microapps-api-openapi.yml
  format: yaml
  label: Tiled Microapps API
  slug: tiled-microapps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiled/openapi/tiled-microapps-api-openapi.yml
- filename: tiled-personalization-api-openapi.yml
  format: yaml
  label: Tiled Personalization API
  slug: tiled-personalization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiled/openapi/tiled-personalization-api-openapi.yml
- filename: tiled-sharedmicroapps-api-openapi.yml
  format: yaml
  label: Tiled Sharedmicroapps API
  slug: tiled-sharedmicroapps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiled/openapi/tiled-sharedmicroapps-api-openapi.yml
- filename: tiled-universal-link-api-openapi.yml
  format: yaml
  label: Tiled universal link API
  slug: tiled-universal-link-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiled/openapi/tiled-universal-link-api-openapi.yml
- filename: tiled-users-api-openapi.yml
  format: yaml
  label: Tiled Users API
  slug: tiled-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiled/openapi/tiled-users-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Tiled Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tiled declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Tiled
provider_slug: tiled
scheme_count: 2
schemes:
- applies_to: Tiled API (https://v1.tiled.co)
  evidence: All endpoints must be accompanied with an `apiKey` as a url param. If the request is a `POST` or `PUT`, `apiKey` can instead be passed in the JSON body.
  how_to_obtain: Admins create keys in Settings → API access (account key) or Settings → Library settings → the library → Integrations → API Keys (library key). The full key is shown only once.
  in: query
  key_types:
  - name: Account Key
    reach: Every library in your account, plus users
  - name: Library Key
    note: User endpoints return a permissions error with a library key.
    reach: Only that library’s microapps, shares, personalization, and analytics
  name: ApiKey
  parameter: apiKey
  rotation: Create a new key of the same kind, update and test the integration, then delete the old key; a deleted key stops working immediately.
  type: apiKey
- applies_to: Tiled MCP (https://mcp.tiled.co)
  evidence: Credentials None. There’s no API key or token. You sign in with your Tiled login.
  how_to_obtain: Add https://mcp.tiled.co as a custom connector in an MCP client that supports sign-in, then sign in with your Tiled login (SSO supported) and approve access.
  name: Tiled sign-in (MCP)
  note: The docs describe a browser sign-in flow and do not name the OAuth grant or scopes.
  type: oauth2
slug: tiled-authentication
source_filename: tiled-authentication.yml
source_heading: Authentication Profile
source_url: https://support.tiled.co/tiled-api
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://support.tiled.co/tiled-api\nsources:\n- https://support.tiled.co/tiled-api\n- https://support.tiled.co/connect-to-the-tiled-mcp-and-start-building\n- openapi/tiled-openapi.yml\ndocs: https://support.tiled.co/tiled-api\nnote: Replaces an earlier extraction that recorded the Bynder connector's OAuth as Tiled's own auth; Bynder OAuth is how Tiled connects OUT to Bynder, not how clients call the Tiled API.\nschemes:\n- type: apiKey\n  name: ApiKey\n  in: query\n  parameter: apiKey\n  applies_to: Tiled API (https://v1.tiled.co)\n  evidence: All endpoints must be accompanied with an `apiKey` as a url param. If the request is a `POST` or `PUT`, `apiKey` can instead be passed in the JSON body.\n  how_to_obtain: Admins create keys in Settings → API access (account key) or Settings → Library settings → the library → Integrations → API Keys (library key). The full key is shown only once.\n  key_types:\n  - name: Account Key\n\
  \    reach: Every library in your account, plus users\n  - name: Library Key\n    reach: Only that library’s microapps, shares, personalization, and analytics\n    note: User endpoints return a permissions error with a library key.\n  rotation: Create a new key of the same kind, update and test the integration, then delete the old key; a deleted key stops working immediately.\n- type: oauth2\n  name: Tiled sign-in (MCP)\n  applies_to: Tiled MCP (https://mcp.tiled.co)\n  evidence: \"Credentials None. There’s no API key or token. You sign in with your Tiled login.\"\n  how_to_obtain: Add https://mcp.tiled.co as a custom connector in an MCP client that supports sign-in, then sign in with your Tiled login (SSO supported) and approve access.\n  note: The docs describe a browser sign-in flow and do not name the OAuth grant or scopes.\n"
source_yaml_url: https://artifacts.apis.io/tiled/authentication/tiled-authentication.yml
summary_line: 2 schemes
tags:
- Company
- No-Code
- Interactive Content
- Micro Apps
- Sales Enablement
- Marketing
- Content Management
- Artificial Intelligence
---
