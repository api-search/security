---
anonymous_access: false
api_key_in: []
api_specs:
- filename: apification-com-account-api-openapi.yml
  format: yaml
  label: Apification Account API
  slug: apification-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apification-com/openapi/apification-com-account-api-openapi.yml
- filename: apification-com-ai-api-openapi.yml
  format: yaml
  label: Apification AI API
  slug: apification-com-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apification-com/openapi/apification-com-ai-api-openapi.yml
- filename: apification-com-auth-api-openapi.yml
  format: yaml
  label: Apification Auth API
  slug: apification-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apification-com/openapi/apification-com-auth-api-openapi.yml
- filename: apification-com-billing-api-openapi.yml
  format: yaml
  label: Apification Billing API
  slug: apification-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apification-com/openapi/apification-com-billing-api-openapi.yml
- filename: apification-com-cloud-api-openapi.yml
  format: yaml
  label: Apification Cloud API
  slug: apification-com-cloud-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apification-com/openapi/apification-com-cloud-api-openapi.yml
- filename: apification-com-file-transformer-api-openapi.yml
  format: yaml
  label: Apification File Transformer API
  slug: apification-com-file-transformer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apification-com/openapi/apification-com-file-transformer-api-openapi.yml
- filename: apification-com-folders-api-openapi.yml
  format: yaml
  label: Apification Folders API
  slug: apification-com-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apification-com/openapi/apification-com-folders-api-openapi.yml
- filename: apification-com-interactive-services-api-openapi.yml
  format: yaml
  label: Apification Interactive services API
  slug: apification-com-interactive-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apification-com/openapi/apification-com-interactive-services-api-openapi.yml
- filename: apification-com-marketplace-api-openapi.yml
  format: yaml
  label: Apification Marketplace API
  slug: apification-com-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apification-com/openapi/apification-com-marketplace-api-openapi.yml
- filename: apification-com-users-api-openapi.yml
  format: yaml
  label: Apification Users API
  slug: apification-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apification-com/openapi/apification-com-users-api-openapi.yml
- filename: apification-com-webhooks-api-openapi.yml
  format: yaml
  label: Apification Webhooks API
  slug: apification-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apification-com/openapi/apification-com-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Apification Authentication
name_suffix: Authentication
oauth_flows: []
overview: Apification secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Apification
provider_slug: apification-com
scheme_count: 1
schemes:
- bearerFormat: API key
  description: 'Use a key created in Settings > API: Authorization: Bearer sk-apification-...'
  name: ApiKeyBearer
  scheme: bearer
  sources:
  - openapi/apification-com-openapi.json
  type: http
slug: apification-com-authentication
source_filename: apification-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: derived\nsource: openapi/apification-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: ApiKeyBearer\n  type: http\n  scheme: bearer\n  bearerFormat: API key\n  description: 'Use a key created in Settings > API: Authorization: Bearer sk-apification-...'\n  sources:\n  - openapi/apification-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/apification-com/authentication/apification-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Cloud
- Automation
- Digital Services
---
