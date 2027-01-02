---
anonymous_access: false
api_key_in: []
api_specs:
- filename: raptor-maps-anomalies-api-openapi.yml
  format: yaml
  label: Raptor Maps Anomalies API
  slug: raptor-maps-anomalies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptor-maps/openapi/raptor-maps-anomalies-api-openapi.yml
- filename: raptor-maps-control-centers-api-openapi.yml
  format: yaml
  label: Raptor Maps Control Centers API
  slug: raptor-maps-control-centers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptor-maps/openapi/raptor-maps-control-centers-api-openapi.yml
- filename: raptor-maps-cyber-assets-api-openapi.yml
  format: yaml
  label: Raptor Maps Cyber Assets API
  slug: raptor-maps-cyber-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptor-maps/openapi/raptor-maps-cyber-assets-api-openapi.yml
- filename: raptor-maps-cyber-systems-api-openapi.yml
  format: yaml
  label: Raptor Maps Cyber Systems API
  slug: raptor-maps-cyber-systems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptor-maps/openapi/raptor-maps-cyber-systems-api-openapi.yml
- filename: raptor-maps-data-upload-api-openapi.yml
  format: yaml
  label: Raptor Maps Data Upload API
  slug: raptor-maps-data-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptor-maps/openapi/raptor-maps-data-upload-api-openapi.yml
- filename: raptor-maps-facilities-api-openapi.yml
  format: yaml
  label: Raptor Maps Facilities API
  slug: raptor-maps-facilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptor-maps/openapi/raptor-maps-facilities-api-openapi.yml
- filename: raptor-maps-file-exports-api-openapi.yml
  format: yaml
  label: Raptor Maps File Exports API
  slug: raptor-maps-file-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptor-maps/openapi/raptor-maps-file-exports-api-openapi.yml
- filename: raptor-maps-ingestor-api-openapi.yml
  format: yaml
  label: Raptor Maps Ingestor API
  slug: raptor-maps-ingestor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptor-maps/openapi/raptor-maps-ingestor-api-openapi.yml
- filename: raptor-maps-inspections-api-openapi.yml
  format: yaml
  label: Raptor Maps Inspections API
  slug: raptor-maps-inspections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptor-maps/openapi/raptor-maps-inspections-api-openapi.yml
- filename: raptor-maps-oauth-api-openapi.yml
  format: yaml
  label: Raptor Maps OAuth API
  slug: raptor-maps-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptor-maps/openapi/raptor-maps-oauth-api-openapi.yml
- filename: raptor-maps-physical-areas-api-openapi.yml
  format: yaml
  label: Raptor Maps Physical Areas API
  slug: raptor-maps-physical-areas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptor-maps/openapi/raptor-maps-physical-areas-api-openapi.yml
- filename: raptor-maps-solar-farms-api-openapi.yml
  format: yaml
  label: Raptor Maps Solar Farms API
  slug: raptor-maps-solar-farms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptor-maps/openapi/raptor-maps-solar-farms-api-openapi.yml
- filename: raptor-maps-solar-inspections-api-openapi.yml
  format: yaml
  label: Raptor Maps Solar Inspections API
  slug: raptor-maps-solar-inspections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptor-maps/openapi/raptor-maps-solar-inspections-api-openapi.yml
- filename: raptor-maps-upload-session-api-openapi.yml
  format: yaml
  label: Raptor Maps Upload Session API
  slug: raptor-maps-upload-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptor-maps/openapi/raptor-maps-upload-session-api-openapi.yml
- filename: raptor-maps-work-order-tasks-api-openapi.yml
  format: yaml
  label: Raptor Maps Work Order Tasks API
  slug: raptor-maps-work-order-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptor-maps/openapi/raptor-maps-work-order-tasks-api-openapi.yml
- filename: raptor-maps-work-orders-api-openapi.yml
  format: yaml
  label: Raptor Maps Work Orders API
  slug: raptor-maps-work-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptor-maps/openapi/raptor-maps-work-orders-api-openapi.yml
auth_types: []
description: Raptor Maps uses OAuth2 client credentials flow to obtain an access token.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Raptor Maps Authentication
name_suffix: Authentication
oauth_flows: []
overview: Raptor Maps declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Raptor Maps
provider_slug: raptor-maps
scheme_count: 2
schemes:
- audience: api://customer-api
  evidence: Use this endpoint to retrieve an API access token with your API Credentials.
  flows:
  - client_credentials
  how_to_obtain: Obtain a client ID and client secret from Raptor Maps (API Credentials).
  name: OAuth2 Client Credentials
  token_lifetime: the API token will expire in 30 days
  token_url: https://api.raptormaps.com/oauth/token
  type: oauth2
  usage: 'Authorization: Bearer <access_token>'
- api: Raptor Comply API
  docs: https://docs.raptorcomply.com/authentication.md
  evidence: 'Every request to the Raptor Comply API requires one header: `X-API-Key`. There are no cookies, no OAuth flows, and no session tokens; the key is the complete authentication model.'
  how_to_obtain: Issued from the Settings page inside Raptor Comply by a user with the Organization Admin role; each key is scoped to a single organization and shown only once.
  in: header
  key_prefix: rc_live_
  name: X-API-Key
  type: apiKey
slug: raptor-maps-authentication
source_filename: raptor-maps-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.raptormaps.com/reference/get-api-access-token.md
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.raptormaps.com/reference/get-api-access-token.md\nsources:\n- https://docs.raptormaps.com/reference/get-api-access-token.md\n- https://docs.raptormaps.com/reference/get-api-access-token\n- https://docs.raptormaps.com/reference/apiv2solar_inspectionsinspection_uuidtoken\n- https://docs.raptormaps.com/reference/get-api-access-token\n- https://docs.raptormaps.com/reference/reference-getting-started.md\n- https://docs.raptorcomply.com/authentication.md\ndescription: Raptor Maps uses OAuth2 client credentials flow to obtain an access token.\nschemes:\n- type: oauth2\n  name: OAuth2 Client Credentials\n  evidence: Use this endpoint to retrieve an API access token with your API Credentials.\n  flows:\n  - client_credentials\n  token_url: https://api.raptormaps.com/oauth/token\n  how_to_obtain: Obtain a client ID and client secret from Raptor Maps (API Credentials).\n  token_lifetime:\
  \ the API token will expire in 30 days\n  audience: api://customer-api\n  usage: 'Authorization: Bearer <access_token>'\n- type: apiKey\n  name: X-API-Key\n  in: header\n  api: Raptor Comply API\n  evidence: 'Every request to the Raptor Comply API requires one header: `X-API-Key`. There are no cookies, no OAuth flows, and no session tokens; the key is the complete authentication model.'\n  key_prefix: rc_live_\n  how_to_obtain: Issued from the Settings page inside Raptor Comply by a user with the Organization Admin role; each key is scoped to a single organization and shown only once.\n  docs: https://docs.raptorcomply.com/authentication.md\ndocs: https://docs.raptormaps.com/reference/get-api-access-token.md\n"
source_yaml_url: https://artifacts.apis.io/raptor-maps/authentication/raptor-maps-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Solar
- Renewable Energy
- Asset Management
- Drones
- Geospatial
- Inspection
- NERC CIP
- Compliance
---
