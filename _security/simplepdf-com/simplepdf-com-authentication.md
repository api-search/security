---
anonymous_access: false
api_key_in: []
api_specs:
- filename: simplepdf-com-document-api-openapi.yml
  format: yaml
  label: SimplePDF Document API
  slug: simplepdf-com-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplepdf-com/openapi/simplepdf-com-document-api-openapi.yml
- filename: simplepdf-com-submission-api-openapi.yml
  format: yaml
  label: SimplePDF Submission API
  slug: simplepdf-com-submission-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplepdf-com/openapi/simplepdf-com-submission-api-openapi.yml
- filename: simplepdf-com-pre-fill-api-openapi.yml
  format: yaml
  label: SimplePDF Pre Fill API
  slug: simplepdf-com-pre-fill-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplepdf-com/openapi/simplepdf-com-pre-fill-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SimplePDF Authentication
name_suffix: Authentication
oauth_flows: []
overview: SimplePDF secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: SimplePDF
provider_slug: simplepdf-com
scheme_count: 1
schemes:
- base_url: https://your_company_identifier.simplepdf.com/api/v1
  description: 'API key sent as Authorization: Bearer; server-only, the key never ships to the browser. API access is included in the Premium plan.'
  key_prefix: spdf_
  name: Authorization
  scheme: bearer
  sources:
  - openapi/simplepdf-com-openapi.yml
  type: http
slug: simplepdf-com-authentication
source_filename: simplepdf-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: searched\nsource: https://simplepdf.com/developers\nsummary:\n  types:\n  - http\nschemes:\n- name: Authorization\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/simplepdf-com-openapi.yml\n  description: 'API key sent as Authorization: Bearer; server-only, the key never\n    ships to the browser. API access is included in the Premium plan.'\n  key_prefix: spdf_\n  base_url: https://your_company_identifier.simplepdf.com/api/v1\ndocs: https://simplepdf.com/api/\nmcp:\n  endpoints:\n  - url: https://simplepdf.com/mcp\n    auth: OAuth sign-in (members choose the organization the connection uses)\n  - url: https://{companyIdentifier}.simplepdf.com/mcp\n    auth: 'API key (Authorization: Bearer spdf_...) or OAuth'\n  source: https://simplepdf.com/developers\n"
source_yaml_url: https://artifacts.apis.io/simplepdf-com/authentication/simplepdf-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- PDF
- Document Editing
- E-Signature
- Forms
- Embedded SDK
- Webhook
- MCP
---
