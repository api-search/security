---
anonymous_access: false
api_key_in: []
api_specs:
- filename: smartpdf-ru-api-keys-api-openapi.yml
  format: yaml
  label: SmartPDF API Keys API
  slug: smartpdf-ru-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartpdf-ru/openapi/smartpdf-ru-api-keys-api-openapi.yml
- filename: smartpdf-ru-operations-api-openapi.yml
  format: yaml
  label: SmartPDF Operations API
  slug: smartpdf-ru-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartpdf-ru/openapi/smartpdf-ru-operations-api-openapi.yml
- filename: smartpdf-ru-pricing-api-openapi.yml
  format: yaml
  label: SmartPDF Pricing API
  slug: smartpdf-ru-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartpdf-ru/openapi/smartpdf-ru-pricing-api-openapi.yml
- filename: smartpdf-ru-tasks-api-openapi.yml
  format: yaml
  label: SmartPDF Tasks API
  slug: smartpdf-ru-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartpdf-ru/openapi/smartpdf-ru-tasks-api-openapi.yml
- filename: smartpdf-ru-upload-api-openapi.yml
  format: yaml
  label: SmartPDF Upload API
  slug: smartpdf-ru-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartpdf-ru/openapi/smartpdf-ru-upload-api-openapi.yml
auth_types: []
description: Authentication schemes for SmartPDF API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: SmartPDF Authentication
name_suffix: Authentication
oauth_flows: []
overview: SmartPDF declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: SmartPDF
provider_slug: smartpdf-ru
scheme_count: 2
schemes:
- evidence: 'Каждый запрос к API — с ключом в одном из заголовков:'
  header: X-API-Key
  location: header
  name: X-API-Key
  type: apiKey
- evidence: 'Каждый запрос к API — с ключом в одном из заголовков:'
  header: Authorization
  location: header
  name: Authorization Bearer
  type: apiKey
slug: smartpdf-ru-authentication
source_filename: smartpdf-ru-authentication.yml
source_heading: Authentication Profile
source_url: https://smartpdf.ru/developers/docs/auth.md
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://smartpdf.ru/developers/docs/auth.md\nsources:\n- https://smartpdf.ru/developers/docs/auth.md\n- https://smartpdf.ru/developers/docs/auth\n- https://smartpdf.ru/developers/docs/quickstart.md\n- https://smartpdf.ru/developers/docs/quickstart\ndescription: Authentication schemes for SmartPDF API\nschemes:\n- type: apiKey\n  name: X-API-Key\n  evidence: 'Каждый запрос к API — с ключом в одном из заголовков:'\n  location: header\n  header: X-API-Key\n- type: apiKey\n  name: Authorization Bearer\n  evidence: 'Каждый запрос к API — с ключом в одном из заголовков:'\n  location: header\n  header: Authorization\nnote: No OAuth2 or other authentication methods are documented.\ndocs: https://smartpdf.ru/developers/docs/auth.md\n"
source_yaml_url: https://artifacts.apis.io/smartpdf-ru/authentication/smartpdf-ru-authentication.yml
summary_line: 2 schemes
tags:
- PDF
- Conversion
- Online Tool
- Free
- Russia
---
