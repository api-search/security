---
anonymous_access: false
api_key_in: []
api_specs:
- filename: shortsync-app-analytics-api-openapi.yml
  format: yaml
  label: ShortSync Analytics API
  slug: shortsync-app-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortsync-app/openapi/shortsync-app-analytics-api-openapi.yml
- filename: shortsync-app-billing-api-openapi.yml
  format: yaml
  label: ShortSync Billing API
  slug: shortsync-app-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortsync-app/openapi/shortsync-app-billing-api-openapi.yml
- filename: shortsync-app-comment-dms-api-openapi.yml
  format: yaml
  label: ShortSync Comment DMs API
  slug: shortsync-app-comment-dms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortsync-app/openapi/shortsync-app-comment-dms-api-openapi.yml
- filename: shortsync-app-connections-api-openapi.yml
  format: yaml
  label: ShortSync Connections API
  slug: shortsync-app-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortsync-app/openapi/shortsync-app-connections-api-openapi.yml
- filename: shortsync-app-identity-api-openapi.yml
  format: yaml
  label: ShortSync Identity API
  slug: shortsync-app-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortsync-app/openapi/shortsync-app-identity-api-openapi.yml
- filename: shortsync-app-imports-api-openapi.yml
  format: yaml
  label: ShortSync Imports API
  slug: shortsync-app-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortsync-app/openapi/shortsync-app-imports-api-openapi.yml
- filename: shortsync-app-inbox-api-openapi.yml
  format: yaml
  label: ShortSync Inbox API
  slug: shortsync-app-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortsync-app/openapi/shortsync-app-inbox-api-openapi.yml
- filename: shortsync-app-podcast-api-openapi.yml
  format: yaml
  label: ShortSync Podcast API
  slug: shortsync-app-podcast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortsync-app/openapi/shortsync-app-podcast-api-openapi.yml
- filename: shortsync-app-posts-api-openapi.yml
  format: yaml
  label: ShortSync Posts API
  slug: shortsync-app-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortsync-app/openapi/shortsync-app-posts-api-openapi.yml
- filename: shortsync-app-repurposing-api-openapi.yml
  format: yaml
  label: ShortSync Repurposing API
  slug: shortsync-app-repurposing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortsync-app/openapi/shortsync-app-repurposing-api-openapi.yml
- filename: shortsync-app-team-api-openapi.yml
  format: yaml
  label: ShortSync Team API
  slug: shortsync-app-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortsync-app/openapi/shortsync-app-team-api-openapi.yml
- filename: shortsync-app-uploads-api-openapi.yml
  format: yaml
  label: ShortSync Uploads API
  slug: shortsync-app-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortsync-app/openapi/shortsync-app-uploads-api-openapi.yml
- filename: shortsync-app-webhooks-api-openapi.yml
  format: yaml
  label: ShortSync Webhooks API
  slug: shortsync-app-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortsync-app/openapi/shortsync-app-webhooks-api-openapi.yml
auth_types: []
description: Authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ShortSync Authentication
name_suffix: Authentication
oauth_flows: []
overview: ShortSync declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: ShortSync
provider_slug: shortsync-app
scheme_count: 1
schemes:
- evidence: 'Every request carries an Authorization header with a Bearer token:'
  header: Authorization
  how_to_obtain: Mint a key from Settings → API, MCP & webhooks; workspace keys start with ss_live_ and are pinned to a workspace, organization keys start with ss_acct_ and work across an organization.
  location: header
  name: Bearer
  scopes:
  - uploads:write
  - posts:read
  - posts:write
  - connections:read
  - analytics:read
  - analytics:write
  - inbox:read
  - inbox:write
  - webhooks:read
  - webhooks:write
  - members:read
  - members:write
  - account:read
  - account:write
  - keys:read
  - keys:write
  type: http-bearer
slug: shortsync-app-authentication
source_filename: shortsync-app-authentication.yml
source_heading: Authentication Profile
source_url: https://www.shortsync.app/docs/api/authentication
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.shortsync.app/docs/api/authentication\nsources:\n- https://www.shortsync.app/docs/api/authentication\n- https://www.shortsync.app/docs/api/getting-started\n- https://www.shortsync.app/docs/api\n- https://www.shortsync.app/auth\ndescription: Authentication\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Every request carries an Authorization header with a Bearer token:'\n  location: header\n  header: Authorization\n  scopes:\n  - uploads:write\n  - posts:read\n  - posts:write\n  - connections:read\n  - analytics:read\n  - analytics:write\n  - inbox:read\n  - inbox:write\n  - webhooks:read\n  - webhooks:write\n  - members:read\n  - members:write\n  - account:read\n  - account:write\n  - keys:read\n  - keys:write\n  how_to_obtain: Mint a key from Settings → API, MCP & webhooks; workspace keys start with ss_live_ and are pinned to a workspace, organization\n\
  \    keys start with ss_acct_ and work across an organization.\nnote: OAuth flows are not available through the API.\ndocs: https://www.shortsync.app/docs/api/authentication\n"
source_yaml_url: https://artifacts.apis.io/shortsync-app/authentication/shortsync-app-authentication.yml
summary_line: 1 scheme
tags:
- Social Media
- Scheduling
- Automation
- Creators
---
