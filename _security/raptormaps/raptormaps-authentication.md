---
anonymous_access: false
api_key_in: []
api_specs:
- filename: raptormaps-anomalies-api-openapi.yml
  format: yaml
  label: Raptormaps Anomalies API
  slug: raptormaps-anomalies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptormaps/openapi/raptormaps-anomalies-api-openapi.yml
- filename: raptormaps-control-centers-api-openapi.yml
  format: yaml
  label: Raptormaps Control Centers API
  slug: raptormaps-control-centers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptormaps/openapi/raptormaps-control-centers-api-openapi.yml
- filename: raptormaps-cyber-assets-api-openapi.yml
  format: yaml
  label: Raptormaps Cyber Assets API
  slug: raptormaps-cyber-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptormaps/openapi/raptormaps-cyber-assets-api-openapi.yml
- filename: raptormaps-cyber-systems-api-openapi.yml
  format: yaml
  label: Raptormaps Cyber Systems API
  slug: raptormaps-cyber-systems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptormaps/openapi/raptormaps-cyber-systems-api-openapi.yml
- filename: raptormaps-data-upload-api-openapi.yml
  format: yaml
  label: Raptormaps Data Upload API
  slug: raptormaps-data-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptormaps/openapi/raptormaps-data-upload-api-openapi.yml
- filename: raptormaps-facilities-api-openapi.yml
  format: yaml
  label: Raptormaps Facilities API
  slug: raptormaps-facilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptormaps/openapi/raptormaps-facilities-api-openapi.yml
- filename: raptormaps-file-exports-api-openapi.yml
  format: yaml
  label: Raptormaps File Exports API
  slug: raptormaps-file-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptormaps/openapi/raptormaps-file-exports-api-openapi.yml
- filename: raptormaps-ingestor-api-openapi.yml
  format: yaml
  label: Raptormaps Ingestor API
  slug: raptormaps-ingestor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptormaps/openapi/raptormaps-ingestor-api-openapi.yml
- filename: raptormaps-inspections-api-openapi.yml
  format: yaml
  label: Raptormaps Inspections API
  slug: raptormaps-inspections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptormaps/openapi/raptormaps-inspections-api-openapi.yml
- filename: raptormaps-oauth-api-openapi.yml
  format: yaml
  label: Raptormaps OAuth API
  slug: raptormaps-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptormaps/openapi/raptormaps-oauth-api-openapi.yml
- filename: raptormaps-physical-areas-api-openapi.yml
  format: yaml
  label: Raptormaps Physical Areas API
  slug: raptormaps-physical-areas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptormaps/openapi/raptormaps-physical-areas-api-openapi.yml
- filename: raptormaps-solar-farms-api-openapi.yml
  format: yaml
  label: Raptormaps Solar Farms API
  slug: raptormaps-solar-farms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptormaps/openapi/raptormaps-solar-farms-api-openapi.yml
- filename: raptormaps-solar-inspections-api-openapi.yml
  format: yaml
  label: Raptormaps Solar Inspections API
  slug: raptormaps-solar-inspections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptormaps/openapi/raptormaps-solar-inspections-api-openapi.yml
- filename: raptormaps-upload-session-api-openapi.yml
  format: yaml
  label: Raptormaps Upload Session API
  slug: raptormaps-upload-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptormaps/openapi/raptormaps-upload-session-api-openapi.yml
- filename: raptormaps-work-order-tasks-api-openapi.yml
  format: yaml
  label: Raptormaps Work Order Tasks API
  slug: raptormaps-work-order-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptormaps/openapi/raptormaps-work-order-tasks-api-openapi.yml
- filename: raptormaps-work-orders-api-openapi.yml
  format: yaml
  label: Raptormaps Work Orders API
  slug: raptormaps-work-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/raptormaps/openapi/raptormaps-work-orders-api-openapi.yml
auth_types: []
description: Authentication schemes for Raptor Maps API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Raptormaps Authentication
name_suffix: Authentication
oauth_flows: []
overview: Raptormaps declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Raptormaps
provider_slug: raptormaps
scheme_count: 1
schemes:
- evidence: Use this endpoint to retrieve an API access token with your API Credentials.
  flows:
  - client_credentials
  how_to_obtain: Obtain client_id and client_secret from your Raptor Maps API Credentials page.
  name: OAuth2 Client Credentials
  token_url: https://api.raptormaps.com/oauth/token
  type: oauth2
slug: raptormaps-authentication
source_filename: raptormaps-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.raptormaps.com/reference/get-api-access-token.md
source_yaml: "generated: '2026-12-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.raptormaps.com/reference/get-api-access-token.md\nsources:\n- https://docs.raptormaps.com/reference/get-api-access-token.md\n- https://docs.raptormaps.com/reference/get-api-access-token\n- https://docs.raptormaps.com/reference/apiv2solar_inspectionsinspection_uuidtoken\n- https://docs.raptormaps.com/reference/get-api-access-token\ndescription: Authentication schemes for Raptor Maps API\nschemes:\n- type: oauth2\n  name: OAuth2 Client Credentials\n  evidence: Use this endpoint to retrieve an API access token with your API Credentials.\n  flows:\n  - client_credentials\n  token_url: https://api.raptormaps.com/oauth/token\n  how_to_obtain: Obtain client_id and client_secret from your Raptor Maps API Credentials page.\ndocs: https://docs.raptormaps.com/reference/get-api-access-token.md\n"
source_yaml_url: https://artifacts.apis.io/raptormaps/authentication/raptormaps-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Solar
- Artificial Intelligence
- Drone
- Energy
---
