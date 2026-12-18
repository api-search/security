---
anonymous_access: false
api_key_in: []
api_specs:
- filename: geodesic-intelligence-admin-api-openapi.yml
  format: yaml
  label: Geodesic Intelligence Admin API
  slug: geodesic-intelligence-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geodesic-intelligence/openapi/geodesic-intelligence-admin-api-openapi.yml
- filename: geodesic-intelligence-antibody-api-openapi.yml
  format: yaml
  label: Geodesic Intelligence Antibody API
  slug: geodesic-intelligence-antibody-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geodesic-intelligence/openapi/geodesic-intelligence-antibody-api-openapi.yml
- filename: geodesic-intelligence-auth-api-openapi.yml
  format: yaml
  label: Geodesic Intelligence Auth API
  slug: geodesic-intelligence-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geodesic-intelligence/openapi/geodesic-intelligence-auth-api-openapi.yml
- filename: geodesic-intelligence-billing-api-openapi.yml
  format: yaml
  label: Geodesic Intelligence Billing API
  slug: geodesic-intelligence-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geodesic-intelligence/openapi/geodesic-intelligence-billing-api-openapi.yml
- filename: geodesic-intelligence-catalog-api-openapi.yml
  format: yaml
  label: Geodesic Intelligence Catalog API
  slug: geodesic-intelligence-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geodesic-intelligence/openapi/geodesic-intelligence-catalog-api-openapi.yml
- filename: geodesic-intelligence-credit-campaigns-api-openapi.yml
  format: yaml
  label: Geodesic Intelligence Credit Campaigns API
  slug: geodesic-intelligence-credit-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geodesic-intelligence/openapi/geodesic-intelligence-credit-campaigns-api-openapi.yml
- filename: geodesic-intelligence-credits-api-openapi.yml
  format: yaml
  label: Geodesic Intelligence Credits API
  slug: geodesic-intelligence-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geodesic-intelligence/openapi/geodesic-intelligence-credits-api-openapi.yml
- filename: geodesic-intelligence-health-api-openapi.yml
  format: yaml
  label: Geodesic Intelligence Health API
  slug: geodesic-intelligence-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geodesic-intelligence/openapi/geodesic-intelligence-health-api-openapi.yml
- filename: geodesic-intelligence-jobs-api-openapi.yml
  format: yaml
  label: Geodesic Intelligence Jobs API
  slug: geodesic-intelligence-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geodesic-intelligence/openapi/geodesic-intelligence-jobs-api-openapi.yml
- filename: geodesic-intelligence-keys-api-openapi.yml
  format: yaml
  label: Geodesic Intelligence Keys API
  slug: geodesic-intelligence-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geodesic-intelligence/openapi/geodesic-intelligence-keys-api-openapi.yml
- filename: geodesic-intelligence-oauth-api-openapi.yml
  format: yaml
  label: Geodesic Intelligence OAuth API
  slug: geodesic-intelligence-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geodesic-intelligence/openapi/geodesic-intelligence-oauth-api-openapi.yml
- filename: geodesic-intelligence-organizations-api-openapi.yml
  format: yaml
  label: Geodesic Intelligence Organizations API
  slug: geodesic-intelligence-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geodesic-intelligence/openapi/geodesic-intelligence-organizations-api-openapi.yml
- filename: geodesic-intelligence-pipelines-api-openapi.yml
  format: yaml
  label: Geodesic Intelligence Pipelines API
  slug: geodesic-intelligence-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geodesic-intelligence/openapi/geodesic-intelligence-pipelines-api-openapi.yml
- filename: geodesic-intelligence-quota-api-openapi.yml
  format: yaml
  label: Geodesic Intelligence Quota API
  slug: geodesic-intelligence-quota-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geodesic-intelligence/openapi/geodesic-intelligence-quota-api-openapi.yml
- filename: geodesic-intelligence-uploads-api-openapi.yml
  format: yaml
  label: Geodesic Intelligence Uploads API
  slug: geodesic-intelligence-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geodesic-intelligence/openapi/geodesic-intelligence-uploads-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Geodesic Intelligence Authentication
name_suffix: Authentication
oauth_flows: []
overview: Geodesic Intelligence declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Geodesic Intelligence
provider_slug: geodesic-intelligence
scheme_count: 2
schemes:
- description: 'API key sent as `Authorization: Bearer $MODEL_PLATFORM_API_KEY` on every call (per the API page examples). Keys are managed via GET/POST /api/keys and DELETE /api/keys/{key_id}; CreateApiKeyRequest takes `label` and `models`, and a restricted key is narrowed to the models it names (list_jobs description).'
  evidence: https://www.geodesiclab.com/api
  header: Authorization
  in: header
  name: apiKeyBearer
  scheme: bearer
  type: http
- description: OAuth 2.0 authorization server for the MCP resource https://platform.geodesiclab.com/api/mcp ("NovaDDE Model Platform"); bearer tokens in header.
  flows:
    authorizationCode:
      grant_types:
      - authorization_code
      - refresh_token
      pkce: S256
      token_endpoint_auth_methods:
      - none
      - private_key_jwt
  issuer: https://platform.geodesiclab.com
  metadata_url: https://platform.geodesiclab.com/.well-known/oauth-authorization-server
  name: oauth2
  protected_resource_metadata: https://platform.geodesiclab.com/.well-known/oauth-protected-resource
  scopes:
  - jobs:read
  - jobs:write
  type: oauth2
slug: geodesic-intelligence-authentication
source_filename: geodesic-intelligence-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource:\n- https://www.geodesiclab.com/api\n- https://platform.geodesiclab.com/.well-known/oauth-authorization-server\n- https://platform.geodesiclab.com/.well-known/oauth-protected-resource\ndocs: https://www.geodesiclab.com/api\nnote: The published OpenAPI (https://platform.geodesiclab.com/openapi.json, 0.1.0) declares no securitySchemes; it\n  models auth as an `authorization` header parameter on 92 operations. The schemes below come from the API page and\n  the platform's published OAuth discovery documents (fetched with GET; no auth endpoint was called).\nschemes:\n- name: apiKeyBearer\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  description: >-\n    API key sent as `Authorization: Bearer $MODEL_PLATFORM_API_KEY` on every call (per the API page examples).\n    Keys are managed via GET/POST /api/keys and DELETE /api/keys/{key_id}; CreateApiKeyRequest takes `label` and\n    `models`, and a restricted\
  \ key is narrowed to the models it names (list_jobs description).\n  evidence: https://www.geodesiclab.com/api\n- name: oauth2\n  type: oauth2\n  description: OAuth 2.0 authorization server for the MCP resource https://platform.geodesiclab.com/api/mcp\n    (\"NovaDDE Model Platform\"); bearer tokens in header.\n  issuer: https://platform.geodesiclab.com\n  flows:\n    authorizationCode:\n      pkce: S256\n      grant_types: [authorization_code, refresh_token]\n      token_endpoint_auth_methods: [none, private_key_jwt]\n  scopes: [jobs:read, jobs:write]\n  metadata_url: https://platform.geodesiclab.com/.well-known/oauth-authorization-server\n  protected_resource_metadata: https://platform.geodesiclab.com/.well-known/oauth-protected-resource\n"
source_yaml_url: https://artifacts.apis.io/geodesic-intelligence/authentication/geodesic-intelligence-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Drug Discovery
- Biotechnology
- Protein Structure Prediction
- AI Agents
- Machine Learning Models
---
