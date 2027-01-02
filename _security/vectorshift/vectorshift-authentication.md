---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vectorshift-actions-api-openapi.yml
  format: yaml
  label: VectorShift Actions API
  slug: vectorshift-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-actions-api-openapi.yml
- filename: vectorshift-changes-api-openapi.yml
  format: yaml
  label: VectorShift Changes API
  slug: vectorshift-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-changes-api-openapi.yml
- filename: vectorshift-chatbot-api-openapi.yml
  format: yaml
  label: VectorShift Chatbot API
  slug: vectorshift-chatbot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-chatbot-api-openapi.yml
- filename: vectorshift-chatbots-api-openapi.yml
  format: yaml
  label: VectorShift Chatbots API
  slug: vectorshift-chatbots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-chatbots-api-openapi.yml
- filename: vectorshift-decisions-api-openapi.yml
  format: yaml
  label: VectorShift Decisions API
  slug: vectorshift-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-decisions-api-openapi.yml
- filename: vectorshift-facts-and-figures-api-openapi.yml
  format: yaml
  label: VectorShift facts and figures API
  slug: vectorshift-facts-and-figures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-facts-and-figures-api-openapi.yml
- filename: vectorshift-imports-api-openapi.yml
  format: yaml
  label: VectorShift Imports API
  slug: vectorshift-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-imports-api-openapi.yml
- filename: vectorshift-knowledge-base-api-openapi.yml
  format: yaml
  label: VectorShift Knowledge Base API
  slug: vectorshift-knowledge-base-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-knowledge-base-api-openapi.yml
- filename: vectorshift-model-api-openapi.yml
  format: yaml
  label: VectorShift Model API
  slug: vectorshift-model-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-model-api-openapi.yml
- filename: vectorshift-pipeline-api-openapi.yml
  format: yaml
  label: VectorShift Pipeline API
  slug: vectorshift-pipeline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-pipeline-api-openapi.yml
- filename: vectorshift-pipelines-api-openapi.yml
  format: yaml
  label: VectorShift Pipelines API
  slug: vectorshift-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-pipelines-api-openapi.yml
- filename: vectorshift-record-search-api-openapi.yml
  format: yaml
  label: VectorShift Record Search API
  slug: vectorshift-record-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-record-search-api-openapi.yml
- filename: vectorshift-record-write-jobs-api-openapi.yml
  format: yaml
  label: VectorShift Record Write Jobs API
  slug: vectorshift-record-write-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-record-write-jobs-api-openapi.yml
- filename: vectorshift-records-api-openapi.yml
  format: yaml
  label: VectorShift Records API
  slug: vectorshift-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-records-api-openapi.yml
- filename: vectorshift-scenarios-api-openapi.yml
  format: yaml
  label: VectorShift Scenarios API
  slug: vectorshift-scenarios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-scenarios-api-openapi.yml
- filename: vectorshift-schema-api-openapi.yml
  format: yaml
  label: VectorShift Schema API
  slug: vectorshift-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-schema-api-openapi.yml
- filename: vectorshift-transformation-api-openapi.yml
  format: yaml
  label: VectorShift Transformation API
  slug: vectorshift-transformation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-transformation-api-openapi.yml
- filename: vectorshift-transformations-api-openapi.yml
  format: yaml
  label: VectorShift Transformations API
  slug: vectorshift-transformations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-transformations-api-openapi.yml
- filename: vectorshift-users-api-openapi.yml
  format: yaml
  label: VectorShift Users API
  slug: vectorshift-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-users-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: VectorShift Authentication
name_suffix: Authentication
oauth_flows: []
overview: VectorShift secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: VectorShift
provider_slug: vectorshift
scheme_count: 1
schemes:
- bearerFormat: JWT
  description: Bearer token authentication using API key
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/vectorshift-chatbots-openapi.yml
  - openapi/vectorshift-knowledge-bases-openapi.yml
  - openapi/vectorshift-object-model-openapi.yml
  - openapi/vectorshift-pipelines-openapi.yml
  - openapi/vectorshift-transformations-openapi.yml
  - openapi/vectorshift-users-openapi.yml
  type: http
slug: vectorshift-authentication
source_filename: vectorshift-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/vectorshift-chatbots-openapi.yml, openapi/vectorshift-knowledge-bases-openapi.yml,\n  openapi/vectorshift-object-model-openapi.yml, openapi/vectorshift-pipelines-openapi.yml, openapi/vectorshift-transformations-openapi.yml,\n  openapi/vectorshift-users-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: Bearer token authentication using API key\n  sources:\n  - openapi/vectorshift-chatbots-openapi.yml\n  - openapi/vectorshift-knowledge-bases-openapi.yml\n  - openapi/vectorshift-object-model-openapi.yml\n  - openapi/vectorshift-pipelines-openapi.yml\n  - openapi/vectorshift-transformations-openapi.yml\n  - openapi/vectorshift-users-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/vectorshift/authentication/vectorshift-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Artificial Intelligence
- AI Agents
- Generative AI
- No-Code
- Pipelines
- Knowledge Bases
- RAG
- Workflow Automation
- Chatbots
---
