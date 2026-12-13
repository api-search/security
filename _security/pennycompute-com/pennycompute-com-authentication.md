---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pennycompute-com-account-api-openapi.yml
  format: yaml
  label: PennyCompute Account API
  slug: pennycompute-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennycompute-com/openapi/pennycompute-com-account-api-openapi.yml
- filename: pennycompute-com-billing-api-openapi.yml
  format: yaml
  label: PennyCompute Billing API
  slug: pennycompute-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennycompute-com/openapi/pennycompute-com-billing-api-openapi.yml
- filename: pennycompute-com-dashboard-api-openapi.yml
  format: yaml
  label: PennyCompute Dashboard API
  slug: pennycompute-com-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennycompute-com/openapi/pennycompute-com-dashboard-api-openapi.yml
- filename: pennycompute-com-images-api-openapi.yml
  format: yaml
  label: PennyCompute Images API
  slug: pennycompute-com-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennycompute-com/openapi/pennycompute-com-images-api-openapi.yml
- filename: pennycompute-com-instances-api-openapi.yml
  format: yaml
  label: PennyCompute Instances API
  slug: pennycompute-com-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennycompute-com/openapi/pennycompute-com-instances-api-openapi.yml
- filename: pennycompute-com-jobs-api-openapi.yml
  format: yaml
  label: PennyCompute Jobs API
  slug: pennycompute-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennycompute-com/openapi/pennycompute-com-jobs-api-openapi.yml
- filename: pennycompute-com-services-api-openapi.yml
  format: yaml
  label: PennyCompute Services API
  slug: pennycompute-com-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennycompute-com/openapi/pennycompute-com-services-api-openapi.yml
- filename: pennycompute-com-status-api-openapi.yml
  format: yaml
  label: PennyCompute Status API
  slug: pennycompute-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennycompute-com/openapi/pennycompute-com-status-api-openapi.yml
- filename: pennycompute-com-uploads-api-openapi.yml
  format: yaml
  label: PennyCompute Uploads API
  slug: pennycompute-com-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennycompute-com/openapi/pennycompute-com-uploads-api-openapi.yml
- filename: pennycompute-com-webhooks-api-openapi.yml
  format: yaml
  label: PennyCompute Webhooks API
  slug: pennycompute-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennycompute-com/openapi/pennycompute-com-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: PennyCompute Authentication
name_suffix: Authentication
oauth_flows: []
overview: PennyCompute secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: PennyCompute
provider_slug: pennycompute-com
scheme_count: 1
schemes:
- description: 'A server API key, created in the dashboard at https://app.pennycompute.com under Server API keys. It starts with pc_live_ and is shown once, when it is created. Send it as Authorization: Bearer <key>. A key carries the scopes jobs:read and jobs:write. Submitting and cancelling jobs, preparing uploads and changing webhook endpoints need jobs:write; listing and reading jobs, usage, invoices and webh'
  name: buyerKey
  scheme: bearer
  sources:
  - openapi/pennycompute-com-openapi.json
  type: http
slug: pennycompute-com-authentication
source_filename: pennycompute-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/pennycompute-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: buyerKey\n  type: http\n  scheme: bearer\n  description: 'A server API key, created in the dashboard at https://app.pennycompute.com under\n    Server API keys. It starts with pc_live_ and is shown once, when it is created. Send it\n    as Authorization: Bearer <key>. A key carries the scopes jobs:read and jobs:write. Submitting\n    and cancelling jobs, preparing uploads and changing webhook endpoints need jobs:write; listing\n    and reading jobs, usage, invoices and webh'\n  sources:\n  - openapi/pennycompute-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/pennycompute-com/authentication/pennycompute-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Video
- Cloud Rendering
- Media Processing
---
