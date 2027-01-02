---
anonymous_access: false
api_key_in: []
api_specs:
- filename: opengradient-account-routes-v0-api-openapi.yml
  format: yaml
  label: OpenGradient Account Routes (v0) API
  slug: opengradient-account-routes-v0-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opengradient/openapi/opengradient-account-routes-v0-api-openapi.yml
- filename: opengradient-comment-routes-v0-api-openapi.yml
  format: yaml
  label: OpenGradient Comment Routes (v0) API
  slug: opengradient-comment-routes-v0-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opengradient/openapi/opengradient-comment-routes-v0-api-openapi.yml
- filename: opengradient-galxe-integration-routes-v0-api-openapi.yml
  format: yaml
  label: OpenGradient Galxe Integration Routes (v0) API
  slug: opengradient-galxe-integration-routes-v0-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opengradient/openapi/opengradient-galxe-integration-routes-v0-api-openapi.yml
- filename: opengradient-inference-routes-v0-api-openapi.yml
  format: yaml
  label: OpenGradient Inference Routes (v0) API
  slug: opengradient-inference-routes-v0-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opengradient/openapi/opengradient-inference-routes-v0-api-openapi.yml
- filename: opengradient-model-routes-v0-api-openapi.yml
  format: yaml
  label: OpenGradient Model Routes (v0) API
  slug: opengradient-model-routes-v0-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opengradient/openapi/opengradient-model-routes-v0-api-openapi.yml
- filename: opengradient-organization-routes-v0-api-openapi.yml
  format: yaml
  label: OpenGradient Organization Routes (v0) API
  slug: opengradient-organization-routes-v0-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opengradient/openapi/opengradient-organization-routes-v0-api-openapi.yml
- filename: opengradient-stats-routes-v0-api-openapi.yml
  format: yaml
  label: OpenGradient Stats Routes (v0) API
  slug: opengradient-stats-routes-v0-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opengradient/openapi/opengradient-stats-routes-v0-api-openapi.yml
- filename: opengradient-topic-routes-v0-api-openapi.yml
  format: yaml
  label: OpenGradient Topic Routes (v0) API
  slug: opengradient-topic-routes-v0-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opengradient/openapi/opengradient-topic-routes-v0-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: OpenGradient Authentication
name_suffix: Authentication
oauth_flows:
- password
overview: OpenGradient secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the password flow(s).
provider_name: OpenGradient
provider_slug: opengradient
scheme_count: 1
schemes:
- flows:
  - flow: password
    scopes: 0
  name: OAuth2PasswordBearer
  sources:
  - openapi/opengradient-openapi.json
  type: oauth2
slug: opengradient-authentication
source_filename: opengradient-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: derived\nsource: openapi/opengradient-openapi.json\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - password\nschemes:\n- name: OAuth2PasswordBearer\n  type: oauth2\n  flows:\n  - flow: password\n    scopes: 0\n  sources:\n  - openapi/opengradient-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/opengradient/authentication/opengradient-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Company
- Artificial Intelligence
- Machine Learning
- Private AI
- Research
---
