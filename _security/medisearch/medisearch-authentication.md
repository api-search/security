---
anonymous_access: false
api_key_in: []
api_specs:
- filename: medisearch-fastapi-api-openapi.yml
  format: yaml
  label: MediSearch Fast API
  slug: medisearch-fastapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medisearch/openapi/medisearch-fastapi-api-openapi.yml
- filename: medisearch-healthz-api-openapi.yml
  format: yaml
  label: MediSearch Healthz API
  slug: medisearch-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medisearch/openapi/medisearch-healthz-api-openapi.yml
- filename: medisearch-medisearch-api-api-openapi.yml
  format: yaml
  label: MediSearch MediSearch API
  slug: medisearch-medisearch-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medisearch/openapi/medisearch-medisearch-api-api-openapi.yml
- filename: medisearch-sse-api-openapi.yml
  format: yaml
  label: MediSearch Sse API
  slug: medisearch-sse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medisearch/openapi/medisearch-sse-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: MediSearch Authentication
name_suffix: Authentication
oauth_flows: []
overview: MediSearch declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: MediSearch
provider_slug: medisearch
scheme_count: 1
schemes:
- declared_in_openapi: false
  description: '"key String Your API key for authentication Yes" -- "Your API key for authenticating with the MediSearch API. You can obtain a key by signing up."'
  failure: 403 "Unable to authenticate the request."
  in: body
  name: key
  type: apiKey
slug: medisearch-authentication
source_filename: medisearch-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource: https://medisearch.io/developers/docs\ndocs: https://medisearch.io/developers/docs\nsummary: API key carried in the JSON request body field `key` (not a header); keys are obtained by signing up at https://medisearch.io/developers/signup. The OpenAPI (FastAPI auto-generated) declares no securitySchemes.\nschemes:\n- type: apiKey\n  in: body\n  name: key\n  description: '\"key String Your API key for authentication Yes\" -- \"Your API key for authenticating with the MediSearch API. You can obtain a key by signing up.\"'\n  failure: '403 \"Unable to authenticate the request.\"'\n  declared_in_openapi: false\n"
source_yaml_url: https://artifacts.apis.io/medisearch/authentication/medisearch-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Healthcare
- Medical
- Artificial Intelligence
- Search
- Server-Sent Events
- Clinical Decision Support
---
