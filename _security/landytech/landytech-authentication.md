---
anonymous_access: false
api_key_in: []
api_specs:
- filename: landytech-analytics-api-openapi.yml
  format: yaml
  label: Landytech Analytics API
  slug: landytech-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landytech/openapi/landytech-analytics-api-openapi.yml
- filename: landytech-entity-api-openapi.yml
  format: yaml
  label: Landytech Entity API
  slug: landytech-entity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landytech/openapi/landytech-entity-api-openapi.yml
- filename: landytech-position-api-openapi.yml
  format: yaml
  label: Landytech Position API
  slug: landytech-position-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landytech/openapi/landytech-position-api-openapi.yml
- filename: landytech-transaction-api-openapi.yml
  format: yaml
  label: Landytech Transaction API
  slug: landytech-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/landytech/openapi/landytech-transaction-api-openapi.yml
auth_types: []
description: Basic authentication using a username and API token as password.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Landytech Authentication
name_suffix: Authentication
oauth_flows: []
overview: Landytech declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Landytech
provider_slug: landytech
scheme_count: 1
schemes:
- evidence: Sesame uses Basic authentication for its APIs.
  header: Authorization
  how_to_obtain: Generate an API token in the Sesame Data Experience; the token password and client‑specific username are provided after creation.
  location: header
  name: Basic Authentication
  type: http-basic
slug: landytech-authentication
source_filename: landytech-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.landytech.com/authentication.md
source_yaml: "generated: '2026-12-05'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.landytech.com/authentication.md\nsources:\n- https://docs.landytech.com/authentication.md\n- https://docs.landytech.com/authentication/create-and-manage-your-api-token.md\n- https://docs.landytech.com/authentication/how-to-authenticate.md\n- https://docs.landytech.com/authentication/ip-whitelisting.md\ndescription: Basic authentication using a username and API token as password.\nschemes:\n- type: http-basic\n  name: Basic Authentication\n  evidence: Sesame uses Basic authentication for its APIs.\n  location: header\n  header: Authorization\n  how_to_obtain: Generate an API token in the Sesame Data Experience; the token password and client‑specific username are provided after creation.\ndocs: https://docs.landytech.com/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/landytech/authentication/landytech-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Investment
- Wealth Management
- Asset Aggregation
- Financial Technology
---
