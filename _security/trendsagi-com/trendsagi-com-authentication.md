---
anonymous_access: false
api_key_in: []
api_specs:
- filename: trendsagi-com-ads-integrations-api-openapi.yml
  format: yaml
  label: TrendsAGI Ads Integrations API
  slug: trendsagi-com-ads-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trendsagi-com/openapi/trendsagi-com-ads-integrations-api-openapi.yml
- filename: trendsagi-com-agent-guardrails-api-openapi.yml
  format: yaml
  label: TrendsAGI Agent Guardrails API
  slug: trendsagi-com-agent-guardrails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trendsagi-com/openapi/trendsagi-com-agent-guardrails-api-openapi.yml
- filename: trendsagi-com-agents-api-openapi.yml
  format: yaml
  label: TrendsAGI Agents API
  slug: trendsagi-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trendsagi-com/openapi/trendsagi-com-agents-api-openapi.yml
- filename: trendsagi-com-configuration-api-openapi.yml
  format: yaml
  label: TrendsAGI Configuration API
  slug: trendsagi-com-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trendsagi-com/openapi/trendsagi-com-configuration-api-openapi.yml
- filename: trendsagi-com-context-injection-api-openapi.yml
  format: yaml
  label: TrendsAGI Context Injection API
  slug: trendsagi-com-context-injection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trendsagi-com/openapi/trendsagi-com-context-injection-api-openapi.yml
- filename: trendsagi-com-export-api-openapi.yml
  format: yaml
  label: TrendsAGI Export API
  slug: trendsagi-com-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trendsagi-com/openapi/trendsagi-com-export-api-openapi.yml
- filename: trendsagi-com-integrations-api-openapi.yml
  format: yaml
  label: TrendsAGI Integrations API
  slug: trendsagi-com-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trendsagi-com/openapi/trendsagi-com-integrations-api-openapi.yml
- filename: trendsagi-com-public-api-openapi.yml
  format: yaml
  label: TrendsAGI Public API
  slug: trendsagi-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trendsagi-com/openapi/trendsagi-com-public-api-openapi.yml
- filename: trendsagi-com-recommendations-api-openapi.yml
  format: yaml
  label: TrendsAGI Recommendations API
  slug: trendsagi-com-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trendsagi-com/openapi/trendsagi-com-recommendations-api-openapi.yml
- filename: trendsagi-com-signal-discovery-api-openapi.yml
  format: yaml
  label: TrendsAGI Signal Discovery API
  slug: trendsagi-com-signal-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trendsagi-com/openapi/trendsagi-com-signal-discovery-api-openapi.yml
auth_types: []
description: Authentication schemes as published on the TrendsAGI Ads Platform Connectors integration guide.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: TrendsAGI Authentication
name_suffix: Authentication
oauth_flows: []
overview: TrendsAGI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: TrendsAGI
provider_slug: trendsagi-com
scheme_count: 1
schemes:
- evidence: 'Authorization: Bearer $TRENDSAGI_API_KEY'
  header: Authorization
  how_to_obtain: Set the TRENDSAGI_API_KEY environment variable and include it as a Bearer token in the Authorization header.
  location: header
  name: Bearer
  type: http-bearer
slug: trendsagi-com-authentication
source_filename: trendsagi-com-authentication.yml
source_heading: Authentication Profile
source_url: https://trendsagi.com/api-docs/integrations/ads-oauth-connectors
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://trendsagi.com/api-docs/integrations/ads-oauth-connectors\nsources:\n- https://trendsagi.com/api-docs/integrations/ads-oauth-connectors\n- https://trendsagi.com/api-docs/integrations/ads-executors\ndescription: Authentication schemes as published on the TrendsAGI Ads Platform Connectors integration guide.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Authorization: Bearer $TRENDSAGI_API_KEY'\n  location: header\n  header: Authorization\n  how_to_obtain: Set the TRENDSAGI_API_KEY environment variable and include it as a Bearer token in the Authorization header.\ndocs: https://trendsagi.com/api-docs/integrations/ads-oauth-connectors\n"
source_yaml_url: https://artifacts.apis.io/trendsagi-com/authentication/trendsagi-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Advertising
- Trend Intelligence
- Marketing
- Real-Time Data
---
