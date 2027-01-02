---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: vehicles-dev-api-vehicles-api-openapi.yml
  format: yaml
  label: Vehicles.dev Vehicles API
  slug: vehicles-dev-api-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vehicles-dev-api/openapi/vehicles-dev-api-vehicles-api-openapi.yml
- filename: vehicles-dev-api-control-api-openapi.yml
  format: yaml
  label: Vehicles.dev Control API
  slug: vehicles-dev-api-control-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vehicles-dev-api/openapi/vehicles-dev-api-control-api-openapi.yml
- filename: vehicles-dev-api-operations-api-openapi.yml
  format: yaml
  label: Vehicles.dev Operations API
  slug: vehicles-dev-api-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vehicles-dev-api/openapi/vehicles-dev-api-operations-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Vehicles.dev Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vehicles.dev secures its APIs with http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Vehicles.dev
provider_slug: vehicles-dev-api
scheme_count: 2
schemes:
- applies_to:
  - /v1/vehicles/*
  audience: data plane
  bearerFormat: Product API key
  header: Authorization
  name: apiKeyBearer
  operations: 21
  prefix: vdev_
  scheme: bearer
  sources:
  - openapi/vehicles-dev-api-vehicles-api-openapi.yml
  type: http
- applies_to:
  - /v1/control/*
  audience: dashboard control plane
  bearerFormat: WorkOS access token
  header: Authorization
  identity_provider: WorkOS
  identity_provider_note: The contract labels the token a WorkOS access token. The Vehicles.dev sign-in page redirects to a WorkOS AuthKit tenant (personal-marble-51.authkit.app), which serves OpenID and OAuth metadata. Neither vehicles.dev nor api.vehicles.dev serves that metadata itself.
  name: workosBearer
  operations: 31
  scheme: bearer
  sources:
  - openapi/vehicles-dev-api-control-api-openapi.yml
  type: http
slug: vehicles-dev-api-authentication
source_filename: vehicles-dev-api-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://vehicles.dev/docs#authentication\ndocs: https://vehicles.dev/docs#authentication\nderived_from: openapi/_original/vehicles-dev-api-openapi.json\nnote: 'The contract declares two bearer schemes: apiKeyBearer (a vdev_ product key) for vehicle data and workosBearer\n  (a dashboard session token) for the control plane. An API key sent to a control-plane route returns 401 invalid_credential.'\nsummary:\n  types:\n  - http\n  schemes:\n  - bearer\n  api_key_in:\n  - header\n  oauth2_flows: []\n  planes: 2\nschemes:\n- name: apiKeyBearer\n  type: http\n  scheme: bearer\n  bearerFormat: Product API key\n  header: Authorization\n  prefix: vdev_\n  audience: data plane\n  applies_to:\n  - /v1/vehicles/*\n  operations: 21\n  sources:\n  - openapi/vehicles-dev-api-vehicles-api-openapi.yml\n- name: workosBearer\n  type: http\n  scheme: bearer\n  bearerFormat: WorkOS access token\n  header: Authorization\n  audience: dashboard control\
  \ plane\n  applies_to:\n  - /v1/control/*\n  operations: 31\n  identity_provider: WorkOS\n  identity_provider_note: The contract labels the token a WorkOS access token. The Vehicles.dev sign-in page redirects\n    to a WorkOS AuthKit tenant (personal-marble-51.authkit.app), which serves OpenID and OAuth metadata. Neither\n    vehicles.dev nor api.vehicles.dev serves that metadata itself.\n  sources:\n  - openapi/vehicles-dev-api-control-api-openapi.yml\nunauthenticated_operations:\n- operation: getVehicleDatasetFacts\n  path: /v1/vehicles/dataset-facts\n- operation: getApiLiveness\n  path: /health/live\n- operation: getApiReadiness\n  path: /health/ready\n- operation: getOpenApiDocument\n  path: /openapi.json\nusage:\n  header_format: 'Authorization: Bearer $VEHICLES_API_KEY'\n  scheme_token_case_sensitive: true\n  rejected_forms:\n  - form: lowercase \"bearer\"\n    result: 401 invalid_credential\n  - form: double space after scheme\n    result: 401 invalid_credential\n  - form: query-string\
  \ key\n    result: unsupported\n  - form: HTTP basic\n    result: unsupported\n  - form: Cookie header\n    result: 401 cookie_credentials_rejected\nkey_management:\n  mint: dashboard API keys panel (https://vehicles.dev/dashboard)\n  api: POST /v1/control/api-keys (createControlApiKey) — requires a WorkOS session token, not an API key\n  revoke_api: DELETE /v1/control/api-keys/{id} (revokeControlApiKey)\n  list_api: GET /v1/control/api-keys (listControlApiKeys)\n  secret_visibility: displayed exactly once at creation and never recoverable\n  storage: provider stores only a hash and the last four characters\n  rotation: create-then-revoke; revocation takes effect immediately\n  product_scoping: Keys are scoped to a single product. A key minted for another product on the same platform returns\n    401 invalid_credential.\n  enforcement_scope: Rate limits and credit balances are enforced per account, not per key — splitting traffic across\n    several keys does not raise the throughput ceiling.\n\
  permissions:\n  model: named permissions on machine keys (documented in prose, not in the contract)\n  note: Not OAuth scopes — there is no oauth2 securityScheme and no scopes map in the OpenAPI, so no scopes/ artifact\n    is emitted. These permission strings appear only in the vehicle-history-report section of the docs.\n  observed:\n  - name: reports:order\n    requirement: Creating a history report, and explicitly retrying a durable submitting job, on the machine route\n  - name: reports:read\n    requirement: Polling report status and reading the report result\n  - name: billing:write\n    requirement: The dashboard route for retrying a history-report submission\n  - name: data:read\n    requirement: Listing alerts use this default scope\nordering:\n  note: Authentication runs before schema validation. A request that is both unauthenticated and malformed returns\n    401, never 400.\ntransport_security:\n  https_required: true\n  tls_version_observed: TLSv1.3\n  hsts: false\n  see:\
  \ security/vehicles-dev-api-domain-security.yml\noperational_guidance:\n- Keep the key server-side; the API is not browser-callable and rejects any request carrying an Origin header.\n- Never send a full key to support; redact to the last four characters.\n- Authorization and Cookie headers are redacted from provider logs, so quote x-request-id instead.\nmcp:\n  endpoint: https://mcp.vehicles.dev/mcp\n  scheme: the same vdev_ API key as a Bearer token\n"
source_yaml_url: https://artifacts.apis.io/vehicles-dev-api/authentication/vehicles-dev-api-authentication.yml
summary_line: http · 2 schemes
tags:
- Automotive
- Vehicle Data
- VIN Decoding
- Vehicle Valuation
- Market Value
- Vehicle Listings
- Recalls
- NHTSA
- vPIC
- Vehicle Specifications
- Depreciation
- Ownership Costs
- REST
- OpenAPI
- Vehicle Safety
- Car Listings
- Marketplace
- Pricing
- Cost of Ownership
- Vehicle Images
- MCP
- Agent Tools
- Machine Learning
- Price History
- Vehicle History Reports
---
