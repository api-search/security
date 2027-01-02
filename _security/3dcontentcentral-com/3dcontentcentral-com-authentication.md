---
anonymous_access: false
api_key_in: []
api_specs:
- filename: 3dcontentcentral-com-configuration-api-openapi.yml
  format: yaml
  label: 3D ContentCentral Configuration API
  slug: 3dcontentcentral-com-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3dcontentcentral-com/openapi/3dcontentcentral-com-configuration-api-openapi.yml
- filename: 3dcontentcentral-com-download-api-openapi.yml
  format: yaml
  label: 3D ContentCentral Download API
  slug: 3dcontentcentral-com-download-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3dcontentcentral-com/openapi/3dcontentcentral-com-download-api-openapi.yml
- filename: 3dcontentcentral-com-downloadformat-api-openapi.yml
  format: yaml
  label: 3D ContentCentral Download Format API
  slug: 3dcontentcentral-com-downloadformat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3dcontentcentral-com/openapi/3dcontentcentral-com-downloadformat-api-openapi.yml
- filename: 3dcontentcentral-com-model-api-openapi.yml
  format: yaml
  label: 3D ContentCentral Model API
  slug: 3dcontentcentral-com-model-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3dcontentcentral-com/openapi/3dcontentcentral-com-model-api-openapi.yml
- filename: 3dcontentcentral-com-partnumber-api-openapi.yml
  format: yaml
  label: 3D ContentCentral Part Number API
  slug: 3dcontentcentral-com-partnumber-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3dcontentcentral-com/openapi/3dcontentcentral-com-partnumber-api-openapi.yml
- filename: 3dcontentcentral-com-preview-api-openapi.yml
  format: yaml
  label: 3D ContentCentral Preview API
  slug: 3dcontentcentral-com-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3dcontentcentral-com/openapi/3dcontentcentral-com-preview-api-openapi.yml
- filename: 3dcontentcentral-com-search-api-openapi.yml
  format: yaml
  label: 3D ContentCentral Search API
  slug: 3dcontentcentral-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3dcontentcentral-com/openapi/3dcontentcentral-com-search-api-openapi.yml
- filename: 3dcontentcentral-com-token-api-openapi.yml
  format: yaml
  label: 3D ContentCentral Token API
  slug: 3dcontentcentral-com-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3dcontentcentral-com/openapi/3dcontentcentral-com-token-api-openapi.yml
- filename: 3dcontentcentral-com-product-group-api-openapi.yml
  format: yaml
  label: 3D ContentCentral Product Group API
  slug: 3dcontentcentral-com-product-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3dcontentcentral-com/openapi/3dcontentcentral-com-product-group-api-openapi.yml
- filename: 3dcontentcentral-com-usage-report-api-openapi.yml
  format: yaml
  label: 3D ContentCentral Usage Report API
  slug: 3dcontentcentral-com-usage-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3dcontentcentral-com/openapi/3dcontentcentral-com-usage-report-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: 3D ContentCentral Authentication
name_suffix: Authentication
oauth_flows: []
overview: 3D ContentCentral secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: 3D ContentCentral
provider_slug: 3dcontentcentral-com
scheme_count: 1
schemes:
- description: 3dcc access token
  evidence: https://api.3dcontentcentral.com/demo
  in: header
  name: 3dcc-access-token
  obtained_from:
    method: POST
    operationId: GetTokenBySecretKey
    path: /token
    request: 'JSON body: the supplier catalog secretKey (string)'
    response: access token string ("Returns Access Token for the Supplier Catalog.")
  parameter: Authorization
  scope: one supplier catalog (the demo UI asks for Catalog Id and Secret Key)
  type: apiKey
slug: 3dcontentcentral-com-authentication
source_filename: 3dcontentcentral-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: 3D ContentCentral authentication\ngenerated: '2026-12-30'\nmethod: derived\nsource: https://api.3dcontentcentral.com/swagger/docs/v1\nnote: The Swagger 2.0 document declares no securityDefinitions; the scheme below is derived from the Authorization header parameter (\"3dcc access token\") required on every catalog operation and from the GetTokenBySecretKey operation that issues it. Not exercised -- token endpoints are never called by this pipeline.\nschemes:\n- name: 3dcc-access-token\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: 3dcc access token\n  obtained_from:\n    operationId: GetTokenBySecretKey\n    method: POST\n    path: /token\n    request: 'JSON body: the supplier catalog secretKey (string)'\n    response: access token string (\"Returns Access Token for the Supplier Catalog.\")\n  scope: one supplier catalog (the demo UI asks for Catalog Id and Secret Key)\n  evidence: https://api.3dcontentcentral.com/demo\noperations_unauthenticated:\n\
  - GetTokenBySecretKey\n- GetDownloadFormats3D\n- GetDownloadFormats2D\n"
source_yaml_url: https://artifacts.apis.io/3dcontentcentral-com/authentication/3dcontentcentral-com-authentication.yml
summary_line: apiKey · header 3dcc-access-token · 1 scheme
tags:
- Company
- CAD
- 3D Models
- Product Catalogs
- Manufacturing
- Engineering
- SOLIDWORKS
---
