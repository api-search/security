---
anonymous_access: false
api_key_in: []
api_specs:
- filename: snowsure-ai-ai-data-api-openapi.yml
  format: yaml
  label: SnowSure AI Data API
  slug: snowsure-ai-ai-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snowsure-ai/openapi/snowsure-ai-ai-data-api-openapi.yml
- filename: snowsure-ai-batch-api-openapi.yml
  format: yaml
  label: SnowSure Batch API
  slug: snowsure-ai-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snowsure-ai/openapi/snowsure-ai-batch-api-openapi.yml
- filename: snowsure-ai-el-ni-o-api-openapi.yml
  format: yaml
  label: SnowSure El Niño API
  slug: snowsure-ai-el-ni-o-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snowsure-ai/openapi/snowsure-ai-el-ni-o-api-openapi.yml
- filename: snowsure-ai-forecast-trust-api-openapi.yml
  format: yaml
  label: SnowSure Forecast Trust API
  slug: snowsure-ai-forecast-trust-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snowsure-ai/openapi/snowsure-ai-forecast-trust-api-openapi.yml
- filename: snowsure-ai-forecasts-api-openapi.yml
  format: yaml
  label: SnowSure Forecasts API
  slug: snowsure-ai-forecasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snowsure-ai/openapi/snowsure-ai-forecasts-api-openapi.yml
- filename: snowsure-ai-images-api-openapi.yml
  format: yaml
  label: SnowSure Images API
  slug: snowsure-ai-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snowsure-ai/openapi/snowsure-ai-images-api-openapi.yml
- filename: snowsure-ai-jobs-api-openapi.yml
  format: yaml
  label: SnowSure Jobs API
  slug: snowsure-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snowsure-ai/openapi/snowsure-ai-jobs-api-openapi.yml
- filename: snowsure-ai-journal-api-openapi.yml
  format: yaml
  label: SnowSure Journal API
  slug: snowsure-ai-journal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snowsure-ai/openapi/snowsure-ai-journal-api-openapi.yml
- filename: snowsure-ai-maps-api-openapi.yml
  format: yaml
  label: SnowSure Maps API
  slug: snowsure-ai-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snowsure-ai/openapi/snowsure-ai-maps-api-openapi.yml
- filename: snowsure-ai-ml-ai-trends-api-openapi.yml
  format: yaml
  label: SnowSure ML/AI Trends API
  slug: snowsure-ai-ml-ai-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snowsure-ai/openapi/snowsure-ai-ml-ai-trends-api-openapi.yml
- filename: snowsure-ai-nlweb-api-openapi.yml
  format: yaml
  label: SnowSure NL Web API
  slug: snowsure-ai-nlweb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snowsure-ai/openapi/snowsure-ai-nlweb-api-openapi.yml
- filename: snowsure-ai-resorts-api-openapi.yml
  format: yaml
  label: SnowSure Resorts API
  slug: snowsure-ai-resorts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snowsure-ai/openapi/snowsure-ai-resorts-api-openapi.yml
- filename: snowsure-ai-snow-report-api-openapi.yml
  format: yaml
  label: SnowSure Snow Report API
  slug: snowsure-ai-snow-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snowsure-ai/openapi/snowsure-ai-snow-report-api-openapi.yml
- filename: snowsure-ai-stations-api-openapi.yml
  format: yaml
  label: SnowSure Stations API
  slug: snowsure-ai-stations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snowsure-ai/openapi/snowsure-ai-stations-api-openapi.yml
- filename: snowsure-ai-status-api-openapi.yml
  format: yaml
  label: SnowSure Status API
  slug: snowsure-ai-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snowsure-ai/openapi/snowsure-ai-status-api-openapi.yml
- filename: snowsure-ai-webhooks-api-openapi.yml
  format: yaml
  label: SnowSure Webhooks API
  slug: snowsure-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snowsure-ai/openapi/snowsure-ai-webhooks-api-openapi.yml
auth_types: []
description: Authentication methods for SnowSure APIs
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: SnowSure Authentication
name_suffix: Authentication
oauth_flows: []
overview: SnowSure declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: SnowSure
provider_slug: snowsure-ai
scheme_count: 2
schemes:
- authorize_url: https://www.snowsure.ai/authorize
  evidence: 'account tools (save_resort, subscribe_alerts, book_lodging, …) use OAuth 2.1 (discovery: /.well-known/oauth-authorization-server)'
  flows:
  - authorization_code
  - device_code
  - refresh_token
  how_to_obtain: Register a client via the registration endpoint https://www.snowsure.ai/api/oauth/register
  name: OAuth 2.1
  scopes:
  - saved_resorts
  - alert_subscriptions
  - book_lodging
  type: oauth2
- evidence: 'Authentication: None'
  name: None
  type: other
slug: snowsure-ai-authentication
source_filename: snowsure-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://www.snowsure.ai/.well-known/oauth-authorization-server
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.snowsure.ai/.well-known/oauth-authorization-server\nsources:\n- https://www.snowsure.ai/.well-known/oauth-authorization-server\n- https://www.snowsure.ai/.well-known/agent-quickstart.md\n- https://www.snowsure.ai/developers/mcp\ndescription: Authentication methods for SnowSure APIs\nschemes:\n- type: oauth2\n  name: OAuth 2.1\n  evidence: 'account tools (save_resort, subscribe_alerts, book_lodging, …) use OAuth 2.1 (discovery: /.well-known/oauth-authorization-server)'\n  flows:\n  - authorization_code\n  - device_code\n  - refresh_token\n  authorize_url: https://www.snowsure.ai/authorize\n  scopes:\n  - saved_resorts\n  - alert_subscriptions\n  - book_lodging\n  how_to_obtain: Register a client via the registration endpoint https://www.snowsure.ai/api/oauth/register\n- type: other\n  name: None\n  evidence: 'Authentication: None'\ndocs: https://www.snowsure.ai/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/snowsure-ai/authentication/snowsure-ai-authentication.yml
summary_line: 2 schemes
tags:
- Snow
- Weather
- Forecast
- Ski Resorts
- Real-Time Data
---
