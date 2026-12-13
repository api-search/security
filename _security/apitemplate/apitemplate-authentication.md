---
anonymous_access: false
api_key_in: []
api_specs:
- filename: apitemplate-create-api-openapi.yml
  format: yaml
  label: APITemplate.io Create API
  slug: apitemplate-create-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apitemplate/openapi/apitemplate-create-api-openapi.yml
- filename: apitemplate-create-image-api-openapi.yml
  format: yaml
  label: APITemplate.io Create Image API
  slug: apitemplate-create-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apitemplate/openapi/apitemplate-create-image-api-openapi.yml
- filename: apitemplate-create-pdf-api-openapi.yml
  format: yaml
  label: APITemplate.io Create Pdf API
  slug: apitemplate-create-pdf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apitemplate/openapi/apitemplate-create-pdf-api-openapi.yml
- filename: apitemplate-create-pdf-from-html-api-openapi.yml
  format: yaml
  label: APITemplate.io Create Pdf From Html API
  slug: apitemplate-create-pdf-from-html-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apitemplate/openapi/apitemplate-create-pdf-from-html-api-openapi.yml
- filename: apitemplate-create-pdf-from-url-api-openapi.yml
  format: yaml
  label: APITemplate.io Create Pdf From Url API
  slug: apitemplate-create-pdf-from-url-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apitemplate/openapi/apitemplate-create-pdf-from-url-api-openapi.yml
- filename: apitemplate-create-template-id-template-id-api-openapi.yml
  format: yaml
  label: APITemplate.io Create Template Id Template Id API
  slug: apitemplate-create-template-id-template-id-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apitemplate/openapi/apitemplate-create-template-id-template-id-api-openapi.yml
- filename: apitemplate-create-template-id-template-id-export-type-export-type-output-html-either-0-or-1-filename-filename-api-openapi.yml
  format: yaml
  label: APITemplate.io Create Template Id Template Id Export Type Export Type Output Html Either 0 Or 1 Filename Filename API
  slug: apitemplate-create-template-id-template-id-export-type-export-type-output-html-either-0-or-1-filename-filename-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apitemplate/openapi/apitemplate-create-template-id-template-id-export-type-export-type-output-html-either-0-or-1-filename-filename-api-openapi.yml
- filename: apitemplate-create-template-id-template-id-webhook-1-webhook-url-call-back-url-output-html-either-0-or-1-filename-filename-api-openapi.yml
  format: yaml
  label: APITemplate.io Create Template Id Template Id Webhook 1 Webhook Url Call Back Url Output Html Either 0 Or 1 Filename Filename API
  slug: apitemplate-create-template-id-template-id-webhook-1-webhook-url-call-back-url-output-html-either-0-or-1-filename-filename-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apitemplate/openapi/apitemplate-create-template-id-template-id-webhook-1-webhook-url-call-back-url-output-html-either-0-or-1-filename-filename-api-openapi.yml
- filename: apitemplate-delete-object-api-openapi.yml
  format: yaml
  label: APITemplate.io Delete Object API
  slug: apitemplate-delete-object-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apitemplate/openapi/apitemplate-delete-object-api-openapi.yml
- filename: apitemplate-list-objects-api-openapi.yml
  format: yaml
  label: APITemplate.io List Objects API
  slug: apitemplate-list-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apitemplate/openapi/apitemplate-list-objects-api-openapi.yml
- filename: apitemplate-list-templates-api-openapi.yml
  format: yaml
  label: APITemplate.io List Templates API
  slug: apitemplate-list-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apitemplate/openapi/apitemplate-list-templates-api-openapi.yml
auth_types: []
description: APITemplate.io uses a single API key authentication scheme.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: APITemplate.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: APITemplate.io declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: APITemplate.io
provider_slug: apitemplate
scheme_count: 1
schemes:
- evidence: 'Include your API key in the X-API-KEY header of every API request:'
  header: X-API-KEY
  how_to_obtain: Log in to https://app.apitemplate.io, navigate to API Integration (or directly to https://app.apitemplate.io/manage-api/), and copy the API key.
  location: header
  name: API Key
  type: apiKey
slug: apitemplate-authentication
source_filename: apitemplate-authentication.yml
source_heading: Authentication Profile
source_url: https://apitemplate.io/docs/getting-started/get-api-key/
source_yaml: "generated: '2026-12-07'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://apitemplate.io/docs/getting-started/get-api-key/\nsources:\n- https://apitemplate.io/docs/getting-started/get-api-key/\n- https://apitemplate.io/docs/faq/api-keys/\n- https://apitemplate.io/docs/getting-started/create-account/\n- https://apitemplate.io/docs/getting-started/create-first-template/\ndescription: APITemplate.io uses a single API key authentication scheme.\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: 'Include your API key in the X-API-KEY header of every API request:'\n  location: header\n  header: X-API-KEY\n  how_to_obtain: Log in to https://app.apitemplate.io, navigate to API Integration (or directly to https://app.apitemplate.io/manage-api/), and\n    copy the API key.\ndocs: https://apitemplate.io/docs/getting-started/get-api-key/\n"
source_yaml_url: https://artifacts.apis.io/apitemplate/authentication/apitemplate-authentication.yml
summary_line: 1 scheme
tags:
- Document Generation
- PDF
- Image
- Templates
- Jinja2
---
