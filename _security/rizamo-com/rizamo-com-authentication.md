---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rizamo-com-accounts-api-openapi.yml
  format: yaml
  label: Rizamo Accounts API
  slug: rizamo-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rizamo-com/openapi/rizamo-com-accounts-api-openapi.yml
- filename: rizamo-com-analytics-api-openapi.yml
  format: yaml
  label: Rizamo Analytics API
  slug: rizamo-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rizamo-com/openapi/rizamo-com-analytics-api-openapi.yml
- filename: rizamo-com-billing-api-openapi.yml
  format: yaml
  label: Rizamo Billing API
  slug: rizamo-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rizamo-com/openapi/rizamo-com-billing-api-openapi.yml
- filename: rizamo-com-comment-automations-api-openapi.yml
  format: yaml
  label: Rizamo Comment automations API
  slug: rizamo-com-comment-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rizamo-com/openapi/rizamo-com-comment-automations-api-openapi.yml
- filename: rizamo-com-custom-fields-api-openapi.yml
  format: yaml
  label: Rizamo Custom fields API
  slug: rizamo-com-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rizamo-com/openapi/rizamo-com-custom-fields-api-openapi.yml
- filename: rizamo-com-events-api-openapi.yml
  format: yaml
  label: Rizamo Events API
  slug: rizamo-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rizamo-com/openapi/rizamo-com-events-api-openapi.yml
- filename: rizamo-com-inbox-api-openapi.yml
  format: yaml
  label: Rizamo Inbox API
  slug: rizamo-com-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rizamo-com/openapi/rizamo-com-inbox-api-openapi.yml
- filename: rizamo-com-links-api-openapi.yml
  format: yaml
  label: Rizamo Links API
  slug: rizamo-com-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rizamo-com/openapi/rizamo-com-links-api-openapi.yml
- filename: rizamo-com-media-api-openapi.yml
  format: yaml
  label: Rizamo Media API
  slug: rizamo-com-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rizamo-com/openapi/rizamo-com-media-api-openapi.yml
- filename: rizamo-com-network-posts-api-openapi.yml
  format: yaml
  label: Rizamo Network posts API
  slug: rizamo-com-network-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rizamo-com/openapi/rizamo-com-network-posts-api-openapi.yml
- filename: rizamo-com-posts-api-openapi.yml
  format: yaml
  label: Rizamo Posts API
  slug: rizamo-com-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rizamo-com/openapi/rizamo-com-posts-api-openapi.yml
- filename: rizamo-com-profiles-api-openapi.yml
  format: yaml
  label: Rizamo Profiles API
  slug: rizamo-com-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rizamo-com/openapi/rizamo-com-profiles-api-openapi.yml
- filename: rizamo-com-team-api-openapi.yml
  format: yaml
  label: Rizamo Team API
  slug: rizamo-com-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rizamo-com/openapi/rizamo-com-team-api-openapi.yml
- filename: rizamo-com-webhooks-api-openapi.yml
  format: yaml
  label: Rizamo Webhooks API
  slug: rizamo-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rizamo-com/openapi/rizamo-com-webhooks-api-openapi.yml
auth_types: []
description: Authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Rizamo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Rizamo declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Rizamo
provider_slug: rizamo-com
scheme_count: 1
schemes:
- evidence: Send your key as a bearer token on every request.
  header: Authorization
  how_to_obtain: Create keys in the web app, under Developers. A key starts with rz_live_ and is shown once.
  location: header
  name: Authorization
  type: http-bearer
slug: rizamo-com-authentication
source_filename: rizamo-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.rizamo.com/authentication
source_yaml: "generated: '2026-12-06'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.rizamo.com/authentication\nsources:\n- https://docs.rizamo.com/authentication\n- https://docs.rizamo.com/quickstart\ndescription: Authentication\nschemes:\n- type: http-bearer\n  name: Authorization\n  evidence: Send your key as a bearer token on every request.\n  location: header\n  header: Authorization\n  how_to_obtain: Create keys in the web app, under Developers. A key starts with rz_live_ and is shown once.\ndocs: https://docs.rizamo.com/authentication\n"
source_yaml_url: https://artifacts.apis.io/rizamo-com/authentication/rizamo-com-authentication.yml
summary_line: 1 scheme
tags:
- Social Media API
- AI Agents
- Marketing Automation
- Webhook
- MCP Server
- SDK
- CLI
---
