---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ondeck-ai-auth-api-openapi.yml
  format: yaml
  label: OnDeck AI Auth API
  slug: ondeck-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ondeck-ai/openapi/ondeck-ai-auth-api-openapi.yml
- filename: ondeck-ai-collections-api-openapi.yml
  format: yaml
  label: OnDeck AI Collections API
  slug: ondeck-ai-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ondeck-ai/openapi/ondeck-ai-collections-api-openapi.yml
- filename: ondeck-ai-feedback-api-openapi.yml
  format: yaml
  label: OnDeck AI Feedback API
  slug: ondeck-ai-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ondeck-ai/openapi/ondeck-ai-feedback-api-openapi.yml
- filename: ondeck-ai-inputs-api-openapi.yml
  format: yaml
  label: OnDeck AI Inputs API
  slug: ondeck-ai-inputs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ondeck-ai/openapi/ondeck-ai-inputs-api-openapi.yml
- filename: ondeck-ai-organizations-api-openapi.yml
  format: yaml
  label: OnDeck AI Organizations API
  slug: ondeck-ai-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ondeck-ai/openapi/ondeck-ai-organizations-api-openapi.yml
- filename: ondeck-ai-projects-api-openapi.yml
  format: yaml
  label: OnDeck AI Projects API
  slug: ondeck-ai-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ondeck-ai/openapi/ondeck-ai-projects-api-openapi.yml
- filename: ondeck-ai-queries-api-openapi.yml
  format: yaml
  label: OnDeck AI Queries API
  slug: ondeck-ai-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ondeck-ai/openapi/ondeck-ai-queries-api-openapi.yml
- filename: ondeck-ai-users-api-openapi.yml
  format: yaml
  label: OnDeck AI Users API
  slug: ondeck-ai-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ondeck-ai/openapi/ondeck-ai-users-api-openapi.yml
auth_types: []
description: Authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: OnDeck AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: OnDeck AI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: OnDeck AI
provider_slug: ondeck-ai
scheme_count: 1
schemes:
- evidence: 'Requests should include your API token in an Authorization HTTP header as follows:'
  header: Authorization
  location: header
  name: apiToken
  type: http-bearer
slug: ondeck-ai-authentication
source_filename: ondeck-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.ondeckai.com/api-reference/auth/create-api-token.md
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.ondeckai.com/api-reference/auth/create-api-token.md\nsources:\n- https://docs.ondeckai.com/api-reference/auth/create-api-token.md\n- https://docs.ondeckai.com/api-reference/auth/delete-api-token.md\n- https://docs.ondeckai.com/api-reference/auth/list-api-tokens.md\n- https://docs.ondeckai.com/quickstart.md\ndescription: Authentication\nschemes:\n- type: http-bearer\n  name: apiToken\n  evidence: 'Requests should include your API token in an Authorization HTTP header as follows:'\n  location: header\n  header: Authorization\nnote: No OAuth2, API key, or other authentication methods are documented.\ndocs: https://docs.ondeckai.com/api-reference/auth/create-api-token.md\n"
source_yaml_url: https://artifacts.apis.io/ondeck-ai/authentication/ondeck-ai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Computer Vision
- Video Analysis
- Artificial Intelligence
- Visual Intelligence
- Machine Learning
- Defence
---
