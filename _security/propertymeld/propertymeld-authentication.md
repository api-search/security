---
anonymous_access: false
api_key_in: []
api_specs:
- filename: propertymeld-check-token-api-openapi.yml
  format: yaml
  label: Propertymeld Check Token API
  slug: propertymeld-check-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertymeld/openapi/propertymeld-check-token-api-openapi.yml
- filename: propertymeld-estimates-api-openapi.yml
  format: yaml
  label: Propertymeld Estimates API
  slug: propertymeld-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertymeld/openapi/propertymeld-estimates-api-openapi.yml
- filename: propertymeld-expenditure-api-openapi.yml
  format: yaml
  label: Propertymeld Expenditure API
  slug: propertymeld-expenditure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertymeld/openapi/propertymeld-expenditure-api-openapi.yml
- filename: propertymeld-file-api-openapi.yml
  format: yaml
  label: Propertymeld File API
  slug: propertymeld-file-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertymeld/openapi/propertymeld-file-api-openapi.yml
- filename: propertymeld-invoice-api-openapi.yml
  format: yaml
  label: Propertymeld Invoice API
  slug: propertymeld-invoice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertymeld/openapi/propertymeld-invoice-api-openapi.yml
- filename: propertymeld-management-agent-api-openapi.yml
  format: yaml
  label: Propertymeld Management Agent API
  slug: propertymeld-management-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertymeld/openapi/propertymeld-management-agent-api-openapi.yml
- filename: propertymeld-management-api-openapi.yml
  format: yaml
  label: Propertymeld Management API
  slug: propertymeld-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertymeld/openapi/propertymeld-management-api-openapi.yml
- filename: propertymeld-meld-api-openapi.yml
  format: yaml
  label: Propertymeld Meld API
  slug: propertymeld-meld-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertymeld/openapi/propertymeld-meld-api-openapi.yml
- filename: propertymeld-oauth-api-openapi.yml
  format: yaml
  label: Propertymeld OAuth API
  slug: propertymeld-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertymeld/openapi/propertymeld-oauth-api-openapi.yml
- filename: propertymeld-owner-api-openapi.yml
  format: yaml
  label: Propertymeld Owner API
  slug: propertymeld-owner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertymeld/openapi/propertymeld-owner-api-openapi.yml
- filename: propertymeld-ping-api-openapi.yml
  format: yaml
  label: Propertymeld Ping API
  slug: propertymeld-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertymeld/openapi/propertymeld-ping-api-openapi.yml
- filename: propertymeld-project-api-openapi.yml
  format: yaml
  label: Propertymeld Project API
  slug: propertymeld-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertymeld/openapi/propertymeld-project-api-openapi.yml
- filename: propertymeld-property-api-openapi.yml
  format: yaml
  label: Propertymeld Property API
  slug: propertymeld-property-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertymeld/openapi/propertymeld-property-api-openapi.yml
- filename: propertymeld-property-group-api-openapi.yml
  format: yaml
  label: Propertymeld Property Group API
  slug: propertymeld-property-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertymeld/openapi/propertymeld-property-group-api-openapi.yml
- filename: propertymeld-resident-api-openapi.yml
  format: yaml
  label: Propertymeld Resident API
  slug: propertymeld-resident-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertymeld/openapi/propertymeld-resident-api-openapi.yml
- filename: propertymeld-schema-api-openapi.yml
  format: yaml
  label: Propertymeld Schema API
  slug: propertymeld-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertymeld/openapi/propertymeld-schema-api-openapi.yml
- filename: propertymeld-tag-api-openapi.yml
  format: yaml
  label: Propertymeld Tag API
  slug: propertymeld-tag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertymeld/openapi/propertymeld-tag-api-openapi.yml
- filename: propertymeld-unit-api-openapi.yml
  format: yaml
  label: Propertymeld Unit API
  slug: propertymeld-unit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertymeld/openapi/propertymeld-unit-api-openapi.yml
- filename: propertymeld-vendor-api-openapi.yml
  format: yaml
  label: Propertymeld Vendor API
  slug: propertymeld-vendor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertymeld/openapi/propertymeld-vendor-api-openapi.yml
- filename: propertymeld-vendor-invite-api-openapi.yml
  format: yaml
  label: Propertymeld Vendor Invite API
  slug: propertymeld-vendor-invite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertymeld/openapi/propertymeld-vendor-invite-api-openapi.yml
- filename: propertymeld-work-log-api-openapi.yml
  format: yaml
  label: Propertymeld Work Log API
  slug: propertymeld-work-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertymeld/openapi/propertymeld-work-log-api-openapi.yml
auth_types: []
description: Authentication methods for Property Meld API
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Propertymeld Authentication
name_suffix: Authentication
oauth_flows: []
overview: Propertymeld declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Propertymeld
provider_slug: propertymeld
scheme_count: 3
schemes:
- evidence: "type\": \"apiKey\",\n      \"in\": \"cookie\",\n      \"name\": \"sessionid\""
  location: cookie
  name: sessionid
  type: apiKey
- evidence: "type\": \"http\",\n      \"scheme\": \"basic\""
  header: Authorization
  location: header
  name: basicAuth
  type: http-basic
- evidence: "type\": \"http\",\n      \"scheme\": \"bearer\""
  header: Authorization
  location: header
  name: PMOAuth2AuthenticationV2
  type: http-bearer
slug: propertymeld-authentication
source_filename: propertymeld-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.propertymeld.com/docs/managing-api-keys.md
source_yaml: "generated: '2026-12-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.propertymeld.com/docs/managing-api-keys.md\nsources:\n- https://docs.propertymeld.com/docs/managing-api-keys.md\n- https://docs.propertymeld.com/reference/oauth_token_create.md\n- https://docs.propertymeld.com/docs/managing-api-keys\n- https://docs.propertymeld.com/reference/check_token_retrieve-1.md\ndescription: Authentication methods for Property Meld API\nschemes:\n- type: apiKey\n  name: sessionid\n  evidence: \"type\\\": \\\"apiKey\\\",\\n      \\\"in\\\": \\\"cookie\\\",\\n      \\\"name\\\": \\\"sessionid\\\"\"\n  location: cookie\n- type: http-basic\n  name: basicAuth\n  evidence: \"type\\\": \\\"http\\\",\\n      \\\"scheme\\\": \\\"basic\\\"\"\n  location: header\n  header: Authorization\n- type: http-bearer\n  name: PMOAuth2AuthenticationV2\n  evidence: \"type\\\": \\\"http\\\",\\n      \\\"scheme\\\": \\\"bearer\\\"\"\n  location: header\n  header: Authorization\n\
  note: OAuth client credentials flow is used to obtain a bearer token via the /api/v2/oauth/token/ endpoint. The request body must be application/x-www-form-urlencoded\n  with grant_type, client_id and client_secret.\ndocs: https://docs.propertymeld.com/docs/managing-api-keys.md\n"
source_yaml_url: https://artifacts.apis.io/propertymeld/authentication/propertymeld-authentication.yml
summary_line: 3 schemes
tags:
- Property Maintenance
- Property Management Software
- Artificial Intelligence
- Vendor Management
- Resident Experience
- Maintenance Operations
---
