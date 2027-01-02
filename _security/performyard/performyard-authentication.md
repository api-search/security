---
anonymous_access: false
api_key_in: []
api_specs:
- filename: performyard-auth-api-openapi.yml
  format: yaml
  label: Performyard Auth API
  slug: performyard-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/performyard/openapi/performyard-auth-api-openapi.yml
- filename: performyard-companies-api-openapi.yml
  format: yaml
  label: Performyard Companies API
  slug: performyard-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/performyard/openapi/performyard-companies-api-openapi.yml
- filename: performyard-compensation-api-openapi.yml
  format: yaml
  label: Performyard Compensation API
  slug: performyard-compensation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/performyard/openapi/performyard-compensation-api-openapi.yml
- filename: performyard-employees-api-openapi.yml
  format: yaml
  label: Performyard Employees API
  slug: performyard-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/performyard/openapi/performyard-employees-api-openapi.yml
- filename: performyard-goals-api-openapi.yml
  format: yaml
  label: Performyard Goals API
  slug: performyard-goals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/performyard/openapi/performyard-goals-api-openapi.yml
- filename: performyard-health-api-openapi.yml
  format: yaml
  label: Performyard Health API
  slug: performyard-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/performyard/openapi/performyard-health-api-openapi.yml
- filename: performyard-reporting-api-openapi.yml
  format: yaml
  label: Performyard Reporting API
  slug: performyard-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/performyard/openapi/performyard-reporting-api-openapi.yml
- filename: performyard-review-cycles-api-openapi.yml
  format: yaml
  label: Performyard Review Cycles API
  slug: performyard-review-cycles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/performyard/openapi/performyard-review-cycles-api-openapi.yml
- filename: performyard-review-templates-api-openapi.yml
  format: yaml
  label: Performyard Review Templates API
  slug: performyard-review-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/performyard/openapi/performyard-review-templates-api-openapi.yml
- filename: performyard-reviews-api-openapi.yml
  format: yaml
  label: Performyard Reviews API
  slug: performyard-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/performyard/openapi/performyard-reviews-api-openapi.yml
- filename: performyard-roles-api-openapi.yml
  format: yaml
  label: Performyard Roles API
  slug: performyard-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/performyard/openapi/performyard-roles-api-openapi.yml
- filename: performyard-swagger-api-openapi.yml
  format: yaml
  label: Performyard Swagger API
  slug: performyard-swagger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/performyard/openapi/performyard-swagger-api-openapi.yml
auth_types: []
description: PerformYard uses API keys passed via HTTP headers.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Performyard Authentication
name_suffix: Authentication
oauth_flows: []
overview: Performyard declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Performyard
provider_slug: performyard
scheme_count: 2
schemes:
- evidence: '* **x-api-id**: The unique identifier for each user or client making a request.'
  header: x-api-id
  location: header
  name: API ID
  type: apiKey
- evidence: '* **x-api-key**: This secret key is associated with the x-api-id.'
  header: x-api-key
  location: header
  name: API Key
  type: apiKey
slug: performyard-authentication
source_filename: performyard-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.performyard.com/docs/getting-started.md
source_yaml: "generated: '2026-12-18'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.performyard.com/docs/getting-started.md\nsources:\n- https://docs.performyard.com/docs/getting-started.md\n- https://docs.performyard.com/docs/authentication.md\n- https://docs.performyard.com/docs/verify-your-api-key.md\n- https://docs.performyard.com/reference/get_v1-auth-verify-1.md\ndescription: PerformYard uses API keys passed via HTTP headers.\nschemes:\n- type: apiKey\n  name: API ID\n  evidence: '* **x-api-id**: The unique identifier for each user or client making a request.'\n  location: header\n  header: x-api-id\n- type: apiKey\n  name: API Key\n  evidence: '* **x-api-key**: This secret key is associated with the x-api-id.'\n  location: header\n  header: x-api-key\nnote: Both the API ID and API Key must be included as headers in every request.\ndocs: https://docs.performyard.com/docs/getting-started.md\n"
source_yaml_url: https://artifacts.apis.io/performyard/authentication/performyard-authentication.yml
summary_line: 2 schemes
tags:
- Human Resources
- Performance Management
- Artificial Intelligence
- Software-as-a-Service
- Employee Engagement
- Company
---
