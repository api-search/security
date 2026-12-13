---
anonymous_access: false
api_key_in: []
api_specs:
- filename: posteverywhere-ai-accounts-api-openapi.yml
  format: yaml
  label: PostEverywhere Accounts API
  slug: posteverywhere-ai-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/posteverywhere-ai/openapi/posteverywhere-ai-accounts-api-openapi.yml
- filename: posteverywhere-ai-ai-api-openapi.yml
  format: yaml
  label: PostEverywhere AI API
  slug: posteverywhere-ai-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/posteverywhere-ai/openapi/posteverywhere-ai-ai-api-openapi.yml
- filename: posteverywhere-ai-analytics-api-openapi.yml
  format: yaml
  label: PostEverywhere Analytics API
  slug: posteverywhere-ai-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/posteverywhere-ai/openapi/posteverywhere-ai-analytics-api-openapi.yml
- filename: posteverywhere-ai-auth-api-openapi.yml
  format: yaml
  label: PostEverywhere Auth API
  slug: posteverywhere-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/posteverywhere-ai/openapi/posteverywhere-ai-auth-api-openapi.yml
- filename: posteverywhere-ai-campaigns-api-openapi.yml
  format: yaml
  label: PostEverywhere Campaigns API
  slug: posteverywhere-ai-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/posteverywhere-ai/openapi/posteverywhere-ai-campaigns-api-openapi.yml
- filename: posteverywhere-ai-introspection-api-openapi.yml
  format: yaml
  label: PostEverywhere Introspection API
  slug: posteverywhere-ai-introspection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/posteverywhere-ai/openapi/posteverywhere-ai-introspection-api-openapi.yml
- filename: posteverywhere-ai-media-api-openapi.yml
  format: yaml
  label: PostEverywhere Media API
  slug: posteverywhere-ai-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/posteverywhere-ai/openapi/posteverywhere-ai-media-api-openapi.yml
- filename: posteverywhere-ai-platform-rules-api-openapi.yml
  format: yaml
  label: PostEverywhere Platform Rules API
  slug: posteverywhere-ai-platform-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/posteverywhere-ai/openapi/posteverywhere-ai-platform-rules-api-openapi.yml
- filename: posteverywhere-ai-posts-api-openapi.yml
  format: yaml
  label: PostEverywhere Posts API
  slug: posteverywhere-ai-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/posteverywhere-ai/openapi/posteverywhere-ai-posts-api-openapi.yml
- filename: posteverywhere-ai-webhooks-api-openapi.yml
  format: yaml
  label: PostEverywhere Webhooks API
  slug: posteverywhere-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/posteverywhere-ai/openapi/posteverywhere-ai-webhooks-api-openapi.yml
auth_types: []
description: Authentication uses an API key sent as a Bearer token.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: PostEverywhere Authentication
name_suffix: Authentication
oauth_flows: []
overview: PostEverywhere declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: PostEverywhere
provider_slug: posteverywhere-ai
scheme_count: 1
schemes:
- evidence: 'Send it in the Authorization header of every request: Authorization: Bearer pe_live_your_key_here'
  header: Authorization
  how_to_obtain: Create an API key on the Developers page; the key starts with pe_live_.
  location: header
  name: Authorization
  type: http-bearer
slug: posteverywhere-ai-authentication
source_filename: posteverywhere-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://posteverywhere.ai/help/api-integrations/agent-workspaces
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://posteverywhere.ai/help/api-integrations/agent-workspaces\nsources:\n- https://posteverywhere.ai/help/api-integrations/agent-workspaces\n- https://posteverywhere.ai/help/api-integrations/api-mcp-logs\n- https://posteverywhere.ai/help/api-integrations/getting-an-api-key\n- https://posteverywhere.ai/blog/social-media-oauth-guide\ndescription: Authentication uses an API key sent as a Bearer token.\nschemes:\n- type: http-bearer\n  name: Authorization\n  evidence: 'Send it in the Authorization header of every request: Authorization: Bearer pe_live_your_key_here'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key on the Developers page; the key starts with pe_live_.\ndocs: https://posteverywhere.ai/help/api-integrations/agent-workspaces\n"
source_yaml_url: https://artifacts.apis.io/posteverywhere-ai/authentication/posteverywhere-ai-authentication.yml
summary_line: 1 scheme
tags:
- Social Media
- Artificial Intelligence
- Automation
- Marketing
- Scheduling
---
