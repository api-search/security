---
anonymous_access: false
api_key_in: []
api_specs:
- filename: prosights-enterprise-api-api-openapi.yml
  format: yaml
  label: ProSights Enterprise API
  slug: prosights-enterprise-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosights/openapi/prosights-enterprise-api-api-openapi.yml
auth_types: []
description: Authentication schemes for ProSights APIs
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: ProSights Authentication
name_suffix: Authentication
oauth_flows: []
overview: ProSights declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: ProSights
provider_slug: prosights
scheme_count: 2
schemes:
- evidence: 'Provide the API Key on the request header `X-Prosights-Api-Key` like  `X-Prosights-Api-Key:  {token}`.'
  header: X-Prosights-Api-Key
  how_to_obtain: Navigate to https://prism.prosights.co/app/api-keys or contact support@prosights.co to create an API key.
  location: header
  name: API Key
  type: apiKey
- evidence: Declared in components.securitySchemes of openapi/prosights-openapi.yml; no operation in the enterprise contract requires it except possibly validate-token (which declares no security). The docs describe only the API-key header.
  name: HTTPBearer
  scheme: bearer
  source: openapi/prosights-openapi.yml
  type: http
slug: prosights-authentication
source_filename: prosights-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.prosights.co/core-concepts/authentication.md
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.prosights.co/core-concepts/authentication.md\nsources:\n- https://docs.prosights.co/core-concepts/authentication.md\n- https://docs.prosights.co/core-concepts/authentication\n- https://docs.prosights.co/python-sdk/quickstart.md\n- https://docs.prosights.co/api-reference/quickstart.md\ndescription: Authentication schemes for ProSights APIs\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: 'Provide the API Key on the request header `X-Prosights-Api-Key` like  `X-Prosights-Api-Key:  {token}`.'\n  location: header\n  header: X-Prosights-Api-Key\n  how_to_obtain: Navigate to https://prism.prosights.co/app/api-keys or contact support@prosights.co to create an API key.\n- type: http\n  scheme: bearer\n  name: HTTPBearer\n  evidence: Declared in components.securitySchemes of openapi/prosights-openapi.yml; no operation in the enterprise contract requires it except possibly\
  \ validate-token (which declares no security). The docs describe only the API-key header.\n  source: openapi/prosights-openapi.yml\nnote: No OAuth2 or other authentication methods are documented on the provided pages.\ndocs: https://docs.prosights.co/core-concepts/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/prosights/authentication/prosights-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Data Extraction
- Document AI
- Financial Data
- PDF
- OCR
- Private Equity
- Artificial Intelligence
---
