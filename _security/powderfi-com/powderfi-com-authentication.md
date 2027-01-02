---
anonymous_access: false
api_key_in: []
api_specs:
- filename: powderfi-com-accounts-api-openapi.yml
  format: yaml
  label: Powder /accounts API
  slug: powderfi-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powderfi-com/openapi/powderfi-com-accounts-api-openapi.yml
- filename: powderfi-com-configure-webhook-api-openapi.yml
  format: yaml
  label: Powder /configure Webhook API
  slug: powderfi-com-configure-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powderfi-com/openapi/powderfi-com-configure-webhook-api-openapi.yml
- filename: powderfi-com-file-uploads-api-openapi.yml
  format: yaml
  label: Powder /file Uploads API
  slug: powderfi-com-file-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powderfi-com/openapi/powderfi-com-file-uploads-api-openapi.yml
- filename: powderfi-com-file-uploads-id-api-openapi.yml
  format: yaml
  label: Powder /file Uploads/{id} API
  slug: powderfi-com-file-uploads-id-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powderfi-com/openapi/powderfi-com-file-uploads-id-api-openapi.yml
- filename: powderfi-com-file-uploads-id-data-api-openapi.yml
  format: yaml
  label: Powder /file Uploads/{id}/data API
  slug: powderfi-com-file-uploads-id-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powderfi-com/openapi/powderfi-com-file-uploads-id-data-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Powder Authentication
name_suffix: Authentication
oauth_flows: []
overview: Powder secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Powder
provider_slug: powderfi-com
scheme_count: 1
schemes:
- credential: personal API key issued directly by Powder
  env_var_cli: POWDER_API_TOKEN
  header: 'Authorization: Bearer <token>'
  name: bearerAuth
  obtain: sign up with Powder and request a key, or contact support@powderfi.com
  scheme: bearer
  self_serve: false
  sources:
  - openapi/powderfi-com-powder-api-openapi.yml
  type: http
slug: powderfi-com-authentication
source_filename: powderfi-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: openapi/powderfi-com-powder-api-openapi.yml; https://docs.powderfi.com/docs/partners.md; https://docs.powderfi.com/docs/powder-cli.md\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/powderfi-com-powder-api-openapi.yml\n  header: 'Authorization: Bearer <token>'\n  credential: personal API key issued directly by Powder\n  obtain: sign up with Powder and request a key, or contact support@powderfi.com\n  env_var_cli: POWDER_API_TOKEN\n  self_serve: false\ndocs: https://docs.powderfi.com/docs/partners.md\n"
source_yaml_url: https://artifacts.apis.io/powderfi-com/authentication/powderfi-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Document AI
- Data Extraction
- Wealth Management
- Financial Services
- Fintech
- Compliance
- Artificial Intelligence
---
