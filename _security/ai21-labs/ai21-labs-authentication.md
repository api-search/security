---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ai21-labs-asyncapi.yml
  format: yaml
  label: AI21 Jamba Chat Completions API
  slug: chat-completions
  spec_type: AsyncAPI
  url: https://raw.githubusercontent.com/api-evangelist/ai21-labs/refs/heads/main/asyncapi/ai21-labs-asyncapi.yml
- filename: ai21-labs-library-api-openapi.yml
  format: yaml
  label: AI21 Labs Library API
  slug: ai21-labs-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai21-labs/openapi/ai21-labs-library-api-openapi.yml
- filename: ai21-labs-maestro-api-openapi.yml
  format: yaml
  label: AI21 Labs Maestro API
  slug: ai21-labs-maestro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai21-labs/openapi/ai21-labs-maestro-api-openapi.yml
- filename: ai21-labs-gateway-api-openapi.yml
  format: yaml
  label: AI21 Labs Gateway API
  slug: ai21-labs-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai21-labs/openapi/ai21-labs-gateway-api-openapi.yml
- filename: ai21-labs-harness-api-openapi.yml
  format: yaml
  label: AI21 Labs Harness API
  slug: ai21-labs-harness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai21-labs/openapi/ai21-labs-harness-api-openapi.yml
- filename: ai21-labs-jamba-complete-api-openapi.yml
  format: yaml
  label: AI21 Labs Jamba Complete API
  slug: ai21-labs-jamba-complete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai21-labs/openapi/ai21-labs-jamba-complete-api-openapi.yml
- filename: ai21-labs-library-management-api-openapi.yml
  format: yaml
  label: AI21 Labs Library management API
  slug: ai21-labs-library-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai21-labs/openapi/ai21-labs-library-management-api-openapi.yml
- filename: ai21-labs-rag-engine-api-openapi.yml
  format: yaml
  label: AI21 Labs RAG Engine API
  slug: ai21-labs-rag-engine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai21-labs/openapi/ai21-labs-rag-engine-api-openapi.yml
- filename: ai21-labs-secrets-api-openapi.yml
  format: yaml
  label: AI21 Labs Secrets API
  slug: ai21-labs-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai21-labs/openapi/ai21-labs-secrets-api-openapi.yml
- filename: ai21-labs-solutions-api-openapi.yml
  format: yaml
  label: AI21 Labs Solutions API
  slug: ai21-labs-solutions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai21-labs/openapi/ai21-labs-solutions-api-openapi.yml
- filename: ai21-labs-solutions-preview-api-openapi.yml
  format: yaml
  label: AI21 Labs Solutions Preview API
  slug: ai21-labs-solutions-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai21-labs/openapi/ai21-labs-solutions-preview-api-openapi.yml
- filename: ai21-labs-studio-api-openapi.yml
  format: yaml
  label: AI21 Labs Studio API
  slug: ai21-labs-studio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai21-labs/openapi/ai21-labs-studio-api-openapi.yml
- filename: ai21-labs-tokenwise-api-openapi.yml
  format: yaml
  label: AI21 Labs Tokenwise API
  slug: ai21-labs-tokenwise-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai21-labs/openapi/ai21-labs-tokenwise-api-openapi.yml
- filename: ai21-labs-website-connector-api-openapi.yml
  format: yaml
  label: AI21 Labs Website Connector API
  slug: ai21-labs-website-connector-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai21-labs/openapi/ai21-labs-website-connector-api-openapi.yml
- filename: ai21-labs-chat-completions-api-openapi.yml
  format: yaml
  label: AI21 Labs Chat Completions API
  slug: ai21-labs-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai21-labs/openapi/ai21-labs-chat-completions-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: AI21 Labs Authentication
name_suffix: Authentication
oauth_flows: []
overview: AI21 Labs secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: AI21 Labs
provider_slug: ai21-labs
scheme_count: 1
schemes:
- description: Bearer API key in Authorization header.
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/ai21-labs-openapi.yml
  type: http
slug: ai21-labs-authentication
source_filename: ai21-labs-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/ai21-labs-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: Bearer API key in Authorization header.\n  sources:\n  - openapi/ai21-labs-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/ai21-labs/authentication/ai21-labs-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Foundation Models
- LLM
- Jamba
- Mamba
- RAG
- Agents
- Maestro
- Inference
- Enterprise AI
- Fine-Tuning
---
