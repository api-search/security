---
anonymous_access: false
api_key_in: []
api_specs:
- filename: post-bridge-com-analytics-api-openapi.yml
  format: yaml
  label: Post Bridge Analytics API
  slug: post-bridge-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/post-bridge-com/openapi/post-bridge-com-analytics-api-openapi.yml
- filename: post-bridge-com-media-api-openapi.yml
  format: yaml
  label: Post Bridge Media API
  slug: post-bridge-com-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/post-bridge-com/openapi/post-bridge-com-media-api-openapi.yml
- filename: post-bridge-com-post-results-api-openapi.yml
  format: yaml
  label: Post Bridge Post Results API
  slug: post-bridge-com-post-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/post-bridge-com/openapi/post-bridge-com-post-results-api-openapi.yml
- filename: post-bridge-com-posts-api-openapi.yml
  format: yaml
  label: Post Bridge Posts API
  slug: post-bridge-com-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/post-bridge-com/openapi/post-bridge-com-posts-api-openapi.yml
- filename: post-bridge-com-social-accounts-api-openapi.yml
  format: yaml
  label: Post Bridge Social Accounts API
  slug: post-bridge-com-social-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/post-bridge-com/openapi/post-bridge-com-social-accounts-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Post Bridge Authentication
name_suffix: Authentication
oauth_flows: []
overview: Post Bridge declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Post Bridge
provider_slug: post-bridge-com
scheme_count: 2
schemes:
- evidence: 'OAuth 2.0 (preferred, automatic client registration), or Authorization: Bearer pb_live_... , or ?key=pb_live_... for clients without header support'
  name: OAuth
  type: oauth2
- evidence: 'Keys come from the API Keys page and go in a header: Authorization: Bearer pb_live_your_api_key_here'
  header: Authorization
  how_to_obtain: Grab an API key from your dashboard's API Keys page
  location: header
  name: API Key Bearer token
  type: http-bearer
slug: post-bridge-com-authentication
source_filename: post-bridge-com-authentication.yml
source_heading: Authentication Profile
source_url: https://www.post-bridge.com/mcp/docs
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.post-bridge.com/mcp/docs\nsources:\n- https://www.post-bridge.com/mcp/docs\n- https://support.post-bridge.com/getting-started\n- https://support.post-bridge.com/getting-started/how-to-customize-captions-for-different-social-media-platforms\n- https://support.post-bridge.com/getting-started/how-to-connect-multiple-social-media-accounts-for-automation\nschemes:\n- type: oauth2\n  name: OAuth\n  evidence: 'OAuth 2.0 (preferred, automatic client registration), or Authorization: Bearer pb_live_... , or ?key=pb_live_... for clients without\n    header support'\n- type: http-bearer\n  name: API Key Bearer token\n  evidence: 'Keys come from the API Keys page and go in a header: Authorization: Bearer pb_live_your_api_key_here'\n  location: header\n  header: Authorization\n  how_to_obtain: Grab an API key from your dashboard's API Keys page\ndocs: https://www.post-bridge.com/mcp/docs\n\
  note: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/post-bridge-com/authentication/post-bridge-com-authentication.yml
summary_line: 2 schemes
tags:
- Social Media
- Scheduling
- Marketing
- Artificial Intelligence
- Automation
---
