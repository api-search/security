---
anonymous_access: false
api_key_in: []
api_specs:
- filename: click-agents-api-openapi.yml
  format: yaml
  label: Click Agents API
  slug: click-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/click/openapi/click-agents-api-openapi.yml
- filename: click-byo-credentials-api-openapi.yml
  format: yaml
  label: Click BYO credentials API
  slug: click-byo-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/click/openapi/click-byo-credentials-api-openapi.yml
- filename: click-files-api-openapi.yml
  format: yaml
  label: Click Files API
  slug: click-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/click/openapi/click-files-api-openapi.yml
- filename: click-model-catalog-api-openapi.yml
  format: yaml
  label: Click Model catalog API
  slug: click-model-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/click/openapi/click-model-catalog-api-openapi.yml
- filename: click-platform-api-keys-api-openapi.yml
  format: yaml
  label: Click Platform API keys API
  slug: click-platform-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/click/openapi/click-platform-api-keys-api-openapi.yml
- filename: click-sessions-api-openapi.yml
  format: yaml
  label: Click Sessions API
  slug: click-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/click/openapi/click-sessions-api-openapi.yml
- filename: click-skills-api-openapi.yml
  format: yaml
  label: Click Skills API
  slug: click-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/click/openapi/click-skills-api-openapi.yml
- filename: click-tool-connections-api-openapi.yml
  format: yaml
  label: Click Tool connections API
  slug: click-tool-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/click/openapi/click-tool-connections-api-openapi.yml
- filename: click-webhooks-api-openapi.yml
  format: yaml
  label: Click Webhooks API
  slug: click-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/click/openapi/click-webhooks-api-openapi.yml
auth_types: []
description: Authentication uses a platform API key sent as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Click Authentication
name_suffix: Authentication
oauth_flows: []
overview: Click declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Click
provider_slug: click
scheme_count: 1
schemes:
- evidence: 'curl "$CLICK_API_URL/credentials" -H "Authorization: Bearer $CLICK_API_KEY" -H "Content-Type: application/json" \'
  header: Authorization
  how_to_obtain: Create a platform API key in the Click dashboard.
  location: header
  name: Bearer
  type: http-bearer
slug: click-authentication
source_filename: click-authentication.yml
source_heading: Authentication Profile
source_url: https://useclick.ai/reference/quick-start.md
source_yaml: "generated: '2026-12-14'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://useclick.ai/reference/quick-start.md\nsources:\n- https://useclick.ai/reference/quick-start.md\ndescription: Authentication uses a platform API key sent as a Bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'curl \"$CLICK_API_URL/credentials\" -H \"Authorization: Bearer $CLICK_API_KEY\" -H \"Content-Type: application/json\" \\'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a platform API key in the Click dashboard.\ndocs: https://useclick.ai/reference/quick-start.md\n"
source_yaml_url: https://artifacts.apis.io/click/authentication/click-authentication.yml
summary_line: 1 scheme
tags:
- Managed Agents
- Serverless
---
