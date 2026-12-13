---
anonymous_access: false
api_key_in: []
api_specs:
- filename: scriptgrain-com-billing-api-openapi.yml
  format: yaml
  label: ScriptGrain Billing API
  slug: scriptgrain-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptgrain-com/openapi/scriptgrain-com-billing-api-openapi.yml
- filename: scriptgrain-com-brand-voice-api-openapi.yml
  format: yaml
  label: ScriptGrain Brand voice API
  slug: scriptgrain-com-brand-voice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptgrain-com/openapi/scriptgrain-com-brand-voice-api-openapi.yml
- filename: scriptgrain-com-brief-templates-api-openapi.yml
  format: yaml
  label: ScriptGrain Brief templates API
  slug: scriptgrain-com-brief-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptgrain-com/openapi/scriptgrain-com-brief-templates-api-openapi.yml
- filename: scriptgrain-com-companies-api-openapi.yml
  format: yaml
  label: ScriptGrain Companies API
  slug: scriptgrain-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptgrain-com/openapi/scriptgrain-com-companies-api-openapi.yml
- filename: scriptgrain-com-discovery-api-openapi.yml
  format: yaml
  label: ScriptGrain Discovery API
  slug: scriptgrain-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptgrain-com/openapi/scriptgrain-com-discovery-api-openapi.yml
- filename: scriptgrain-com-guest-sessions-api-openapi.yml
  format: yaml
  label: ScriptGrain Guest sessions API
  slug: scriptgrain-com-guest-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptgrain-com/openapi/scriptgrain-com-guest-sessions-api-openapi.yml
- filename: scriptgrain-com-jobs-api-openapi.yml
  format: yaml
  label: ScriptGrain Jobs API
  slug: scriptgrain-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptgrain-com/openapi/scriptgrain-com-jobs-api-openapi.yml
- filename: scriptgrain-com-page-rewrite-api-openapi.yml
  format: yaml
  label: ScriptGrain Page rewrite API
  slug: scriptgrain-com-page-rewrite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptgrain-com/openapi/scriptgrain-com-page-rewrite-api-openapi.yml
- filename: scriptgrain-com-profiles-api-openapi.yml
  format: yaml
  label: ScriptGrain Profiles API
  slug: scriptgrain-com-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptgrain-com/openapi/scriptgrain-com-profiles-api-openapi.yml
- filename: scriptgrain-com-scoring-api-openapi.yml
  format: yaml
  label: ScriptGrain Scoring API
  slug: scriptgrain-com-scoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptgrain-com/openapi/scriptgrain-com-scoring-api-openapi.yml
- filename: scriptgrain-com-voice-brain-api-openapi.yml
  format: yaml
  label: ScriptGrain Voice Brain API
  slug: scriptgrain-com-voice-brain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptgrain-com/openapi/scriptgrain-com-voice-brain-api-openapi.yml
- filename: scriptgrain-com-voice-monitor-api-openapi.yml
  format: yaml
  label: ScriptGrain Voice monitor API
  slug: scriptgrain-com-voice-monitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptgrain-com/openapi/scriptgrain-com-voice-monitor-api-openapi.yml
- filename: scriptgrain-com-writing-api-openapi.yml
  format: yaml
  label: ScriptGrain Writing API
  slug: scriptgrain-com-writing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptgrain-com/openapi/scriptgrain-com-writing-api-openapi.yml
auth_types: []
description: Authentication methods for ScriptGrain MCP
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: ScriptGrain Authentication
name_suffix: Authentication
oauth_flows: []
overview: ScriptGrain declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: ScriptGrain
provider_slug: scriptgrain-com
scheme_count: 2
schemes:
- evidence: 'send a key you minted yourself as `Authorization: Bearer sg_live_...`'
  header: Authorization
  how_to_obtain: Mint an API key in Settings → API and use the value as the Bearer token.
  location: header
  name: API Key Bearer Token
  type: http-bearer
- evidence: sign in with your ScriptGrain account on the OAuth consent page
  how_to_obtain: Use the OAuth consent page to sign in with your ScriptGrain email and password; the connector mints its own API key after consent.
  name: OAuth Consent Flow
  type: oauth2
slug: scriptgrain-com-authentication
source_filename: scriptgrain-com-authentication.yml
source_heading: Authentication Profile
source_url: https://scriptgrain.com/docs/mcp.md
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://scriptgrain.com/docs/mcp.md\nsources:\n- https://scriptgrain.com/docs/mcp.md\ndescription: Authentication methods for ScriptGrain MCP\nschemes:\n- type: http-bearer\n  name: API Key Bearer Token\n  evidence: 'send a key you minted yourself as `Authorization: Bearer sg_live_...`'\n  location: header\n  header: Authorization\n  how_to_obtain: Mint an API key in Settings → API and use the value as the Bearer token.\n- type: oauth2\n  name: OAuth Consent Flow\n  evidence: sign in with your ScriptGrain account on the OAuth consent page\n  how_to_obtain: Use the OAuth consent page to sign in with your ScriptGrain email and password; the connector mints its own API key after consent.\ndocs: https://scriptgrain.com/docs/mcp.md\n"
source_yaml_url: https://artifacts.apis.io/scriptgrain-com/authentication/scriptgrain-com-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Writing
- Voice
- Content Generation
- Software-as-a-Service
---
