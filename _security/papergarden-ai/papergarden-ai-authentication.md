---
anonymous_access: false
api_key_in: []
api_specs:
- filename: papergarden-ai-books-api-openapi.yml
  format: yaml
  label: Papergarden Books API
  slug: papergarden-ai-books-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/papergarden-ai/openapi/papergarden-ai-books-api-openapi.yml
- filename: papergarden-ai-credits-api-openapi.yml
  format: yaml
  label: Papergarden Credits API
  slug: papergarden-ai-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/papergarden-ai/openapi/papergarden-ai-credits-api-openapi.yml
- filename: papergarden-ai-feedback-api-openapi.yml
  format: yaml
  label: Papergarden Feedback API
  slug: papergarden-ai-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/papergarden-ai/openapi/papergarden-ai-feedback-api-openapi.yml
- filename: papergarden-ai-guide-api-openapi.yml
  format: yaml
  label: Papergarden Guide API
  slug: papergarden-ai-guide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/papergarden-ai/openapi/papergarden-ai-guide-api-openapi.yml
- filename: papergarden-ai-image-jobs-api-openapi.yml
  format: yaml
  label: Papergarden Image Jobs API
  slug: papergarden-ai-image-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/papergarden-ai/openapi/papergarden-ai-image-jobs-api-openapi.yml
- filename: papergarden-ai-images-api-openapi.yml
  format: yaml
  label: Papergarden Images API
  slug: papergarden-ai-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/papergarden-ai/openapi/papergarden-ai-images-api-openapi.yml
- filename: papergarden-ai-orders-api-openapi.yml
  format: yaml
  label: Papergarden Orders API
  slug: papergarden-ai-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/papergarden-ai/openapi/papergarden-ai-orders-api-openapi.yml
- filename: papergarden-ai-shared-api-openapi.yml
  format: yaml
  label: Papergarden Shared API
  slug: papergarden-ai-shared-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/papergarden-ai/openapi/papergarden-ai-shared-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Papergarden Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Papergarden secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Papergarden
provider_slug: papergarden-ai
scheme_count: 1
schemes:
- description: 'Sign in to the user''s papergarden account. Optional for most operations (the bookId is the key); needed for list_books and get_orders without ids. Dynamic client registration: POST https://papergarden.ai/api/auth/oauth2/register. Metadata: https://papergarden.ai/.well-known/oauth-authorization-server/api/auth.'
  flows:
  - authorizationUrl: https://papergarden.ai/api/auth/oauth2/authorize
    flow: authorizationCode
    scopes: 4
    tokenUrl: https://papergarden.ai/api/auth/oauth2/token
  name: oauth2
  sources:
  - openapi/papergarden-ai-openapi.json
  type: oauth2
slug: papergarden-ai-authentication
source_filename: papergarden-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: derived\nsource: openapi/papergarden-ai-openapi.json\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://papergarden.ai/api/auth/oauth2/authorize\n    tokenUrl: https://papergarden.ai/api/auth/oauth2/token\n    scopes: 4\n  description: 'Sign in to the user''s papergarden account. Optional for most operations (the\n    bookId is the key); needed for list_books and get_orders without ids. Dynamic client registration:\n    POST https://papergarden.ai/api/auth/oauth2/register. Metadata: https://papergarden.ai/.well-known/oauth-authorization-server/api/auth.'\n  sources:\n  - openapi/papergarden-ai-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/papergarden-ai/authentication/papergarden-ai-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Company
- Artificial Intelligence
- Children
- Storytelling
- Printing
---
