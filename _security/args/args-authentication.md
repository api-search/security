---
anonymous_access: false
api_key_in: []
api_specs:
- filename: args-auth-api-openapi.yml
  format: yaml
  label: args Auth API
  slug: args-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/args/openapi/args-auth-api-openapi.yml
- filename: args-bug-api-openapi.yml
  format: yaml
  label: args Bug API
  slug: args-bug-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/args/openapi/args-bug-api-openapi.yml
- filename: args-build-api-openapi.yml
  format: yaml
  label: args Build API
  slug: args-build-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/args/openapi/args-build-api-openapi.yml
- filename: args-metrics-api-openapi.yml
  format: yaml
  label: args Metrics API
  slug: args-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/args/openapi/args-metrics-api-openapi.yml
- filename: args-migration-api-openapi.yml
  format: yaml
  label: args Migration API
  slug: args-migration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/args/openapi/args-migration-api-openapi.yml
- filename: args-organization-api-openapi.yml
  format: yaml
  label: args Organization API
  slug: args-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/args/openapi/args-organization-api-openapi.yml
- filename: args-question-api-openapi.yml
  format: yaml
  label: args Question API
  slug: args-question-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/args/openapi/args-question-api-openapi.yml
- filename: args-repository-api-openapi.yml
  format: yaml
  label: args Repository API
  slug: args-repository-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/args/openapi/args-repository-api-openapi.yml
- filename: args-review-api-openapi.yml
  format: yaml
  label: args Review API
  slug: args-review-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/args/openapi/args-review-api-openapi.yml
- filename: args-runner-api-openapi.yml
  format: yaml
  label: args Runner API
  slug: args-runner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/args/openapi/args-runner-api-openapi.yml
- filename: args-task-api-openapi.yml
  format: yaml
  label: args Task API
  slug: args-task-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/args/openapi/args-task-api-openapi.yml
- filename: args-user-api-openapi.yml
  format: yaml
  label: args User API
  slug: args-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/args/openapi/args-user-api-openapi.yml
- filename: args-webhook-api-openapi.yml
  format: yaml
  label: args Webhook API
  slug: args-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/args/openapi/args-webhook-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: args Authentication
name_suffix: Authentication
oauth_flows: []
overview: args secures its APIs with http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: args
provider_slug: args
scheme_count: 2
schemes:
- bearerFormat: JWT
  description: Supabase-issued Bearer JWT (args-server README)
  name: bearerJwt
  scheme: bearer
  sources:
  - openapi/args-openapi.yml
  type: http
- description: Git personal access token over Basic auth (args-server README)
  name: personalAccessToken
  scheme: basic
  sources:
  - openapi/args-openapi.yml
  type: http
slug: args-authentication
source_filename: args-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource: https://args.io/bkdevs/args/args-server/README.md\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerJwt\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: Supabase-issued Bearer JWT (args-server README)\n  sources:\n  - openapi/args-openapi.yml\n- name: personalAccessToken\n  type: http\n  scheme: basic\n  description: Git personal access token over Basic auth (args-server README)\n  sources:\n  - openapi/args-openapi.yml\ndocs: https://args.io/bkdevs/args/args-server/README.md\nflows:\n- name: OAuth device-code flow\n  used_by: args login (args-cli)\n  verification_url: https://args.io/oauth/device\n  host: https://auth.args.io\n  evidence: https://args.io/bkdevs/args/args-cli/README.md\nnote: 'args-server declares a sealed Authenticator with three schemes: JsonWebToken (Supabase-issued Bearer JWT), GitAccessToken (Basic personal access token) and UserAccessToken (accepts either, for endpoints\n  usable\
  \ from both the web app and git). The CLI stores the issued token via git credential approve.'\ndocs_cli: https://args.io/bkdevs/args/args-cli/README.md\n"
source_yaml_url: https://artifacts.apis.io/args/authentication/args-authentication.yml
summary_line: http · 2 schemes
tags:
- Company
- Version Control
- Source Code Hosting
- Code Review
- Developer Tools
- CI/CD
- Open Source
---
