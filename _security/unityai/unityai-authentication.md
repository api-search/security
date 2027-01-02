---
anonymous_access: false
api_key_in: []
api_specs:
- filename: unityai-call-centers-api-openapi.yml
  format: yaml
  label: UnityAI Call Centers API
  slug: unityai-call-centers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unityai/openapi/unityai-call-centers-api-openapi.yml
- filename: unityai-calls-api-openapi.yml
  format: yaml
  label: UnityAI Calls API
  slug: unityai-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unityai/openapi/unityai-calls-api-openapi.yml
- filename: unityai-campaigns-api-openapi.yml
  format: yaml
  label: UnityAI Campaigns API
  slug: unityai-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unityai/openapi/unityai-campaigns-api-openapi.yml
- filename: unityai-credentials-api-openapi.yml
  format: yaml
  label: UnityAI Credentials API
  slug: unityai-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unityai/openapi/unityai-credentials-api-openapi.yml
- filename: unityai-jobs-api-openapi.yml
  format: yaml
  label: UnityAI Jobs API
  slug: unityai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unityai/openapi/unityai-jobs-api-openapi.yml
- filename: unityai-locations-api-openapi.yml
  format: yaml
  label: UnityAI Locations API
  slug: unityai-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unityai/openapi/unityai-locations-api-openapi.yml
- filename: unityai-organizations-api-openapi.yml
  format: yaml
  label: UnityAI Organizations API
  slug: unityai-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unityai/openapi/unityai-organizations-api-openapi.yml
- filename: unityai-phone-numbers-api-openapi.yml
  format: yaml
  label: UnityAI Phone Numbers API
  slug: unityai-phone-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unityai/openapi/unityai-phone-numbers-api-openapi.yml
- filename: unityai-practitioners-api-openapi.yml
  format: yaml
  label: UnityAI Practitioners API
  slug: unityai-practitioners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unityai/openapi/unityai-practitioners-api-openapi.yml
- filename: unityai-strategies-api-openapi.yml
  format: yaml
  label: UnityAI Strategies API
  slug: unityai-strategies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unityai/openapi/unityai-strategies-api-openapi.yml
- filename: unityai-tasks-api-openapi.yml
  format: yaml
  label: UnityAI Tasks API
  slug: unityai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unityai/openapi/unityai-tasks-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: UnityAI Authentication
name_suffix: Authentication
oauth_flows: []
overview: UnityAI declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: UnityAI
provider_slug: unityai
scheme_count: 2
schemes:
- credentials: client_id (uuid) + client_secret, returned exactly once on 201 Created
  evidence: 'ClientApplication schema: "OAuth 2.0 `client_id` for organization-scoped requests." / "OAuth 2.0 `client_secret`. Returned exactly once, on `201 Created`."'
  flow: not stated (a client_id/client_secret pair is issued; the grant type and token URL are not documented)
  name: OAuth 2.0 organization clients
  operations:
  - createOrganization
  - listOrganizationClients
  - createOrganizationClient
  - deleteOrganizationClient
  rotation: createOrganizationClient "Mints an additional OAuth 2.0 client for the organization. Existing clients keep working - this is the first half of a rotation, and DELETE .../clients/{clientId} is the second". The last active client cannot be deactivated (409).
  type: oauth2
- bearerFormat: JWT
  declared_in_contract: false
  evidence: unauthenticated GET https://api.unityai.co/ -> 401 "Jwt is missing" (recorded in apis.yml)
  scheme: bearer
  type: http
slug: unityai-authentication
source_filename: unityai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nname: UnityAI authentication\nsource:\n- https://api.unityai.co/docs/api\n- https://api.unityai.co/openapi.json\ndocs: https://api.unityai.co/docs/api\nnote: The OpenAPI contract declares NO components.securitySchemes and no top-level security, so derive-authentication.py found nothing. The scheme is described in operation and schema prose instead. Each organization gets OAuth 2.0 clients (client_id and client_secret) through POST /organizations/v0 and POST /organizations/v0/{id}/clients. Neither the contract nor the docs reference publish the token endpoint, the grant type or any scopes. Another module recorded that an unauthenticated GET of the api.unityai.co root returns 401 \"Jwt is missing\", which means requests carry a JWT bearer token. This module called no token or auth endpoint.\nschemes:\n- type: oauth2\n  name: OAuth 2.0 organization clients\n  flow: not stated (a client_id/client_secret pair is issued; the grant type and\
  \ token URL are not documented)\n  credentials: client_id (uuid) + client_secret, returned exactly once on 201 Created\n  evidence: 'ClientApplication schema: \"OAuth 2.0 `client_id` for organization-scoped requests.\" / \"OAuth 2.0 `client_secret`. Returned exactly once, on `201 Created`.\"'\n  rotation: 'createOrganizationClient \"Mints an additional OAuth 2.0 client for the organization. Existing clients keep working - this is the first half of a rotation, and DELETE .../clients/{clientId} is the second\". The last active client cannot be deactivated (409).'\n  operations: [createOrganization, listOrganizationClients, createOrganizationClient, deleteOrganizationClient]\n- type: http\n  scheme: bearer\n  bearerFormat: JWT\n  evidence: unauthenticated GET https://api.unityai.co/ -> 401 \"Jwt is missing\" (recorded in apis.yml)\n  declared_in_contract: false\nunauthenticated_error: 'components.responses.Unauthenticated: errors[0].type \"authentication\", slug \"authentication-required\"\
  '\n"
source_yaml_url: https://artifacts.apis.io/unityai/authentication/unityai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Healthcare
- Artificial Intelligence
- Hospital Operations
- Patient Flow
- Patient Logistics
- Workflow Automation
---
