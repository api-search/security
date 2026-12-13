---
anonymous_access: false
api_key_in: []
api_specs:
- filename: shortimize-com-account-management-api-openapi.yml
  format: yaml
  label: Shortimize Account Management API
  slug: shortimize-com-account-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortimize-com/openapi/shortimize-com-account-management-api-openapi.yml
- filename: shortimize-com-authentication-api-openapi.yml
  format: yaml
  label: Shortimize Authentication API
  slug: shortimize-com-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortimize-com/openapi/shortimize-com-authentication-api-openapi.yml
- filename: shortimize-com-collection-management-api-openapi.yml
  format: yaml
  label: Shortimize Collection Management API
  slug: shortimize-com-collection-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortimize-com/openapi/shortimize-com-collection-management-api-openapi.yml
- filename: shortimize-com-data-operations-api-openapi.yml
  format: yaml
  label: Shortimize Data Operations API
  slug: shortimize-com-data-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortimize-com/openapi/shortimize-com-data-operations-api-openapi.yml
- filename: shortimize-com-integration-api-openapi.yml
  format: yaml
  label: Shortimize Integration API
  slug: shortimize-com-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortimize-com/openapi/shortimize-com-integration-api-openapi.yml
- filename: shortimize-com-organisation-management-api-openapi.yml
  format: yaml
  label: Shortimize Organisation Management API
  slug: shortimize-com-organisation-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortimize-com/openapi/shortimize-com-organisation-management-api-openapi.yml
- filename: shortimize-com-statistics-api-openapi.yml
  format: yaml
  label: Shortimize Statistics API
  slug: shortimize-com-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortimize-com/openapi/shortimize-com-statistics-api-openapi.yml
- filename: shortimize-com-video-management-api-openapi.yml
  format: yaml
  label: Shortimize Video Management API
  slug: shortimize-com-video-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortimize-com/openapi/shortimize-com-video-management-api-openapi.yml
auth_types: []
description: Authentication is performed using a Bearer token passed in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Shortimize Authentication
name_suffix: Authentication
oauth_flows: []
overview: Shortimize declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Shortimize
provider_slug: shortimize-com
scheme_count: 1
schemes:
- evidence: Authenticate › Headers Authorization ​ string  ·  required Bearer token for authentication
  header: Authorization
  how_to_obtain: Sign in at https://app.shortimize.com, open your settings and copy the API key shown there.
  location: header
  name: Bearer
  type: http-bearer
slug: shortimize-com-authentication
source_filename: shortimize-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.shortimize.com/docs/authentication
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.shortimize.com/docs/authentication\nsources:\n- https://docs.shortimize.com/docs/authentication\n- https://docs.shortimize.com/quickstart.md\n- https://docs.shortimize.com/quickstart\ndescription: Authentication is performed using a Bearer token passed in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Authenticate › Headers Authorization ​ string  ·  required Bearer token for authentication\n  location: header\n  header: Authorization\n  how_to_obtain: Sign in at https://app.shortimize.com, open your settings and copy the API key shown there.\nnote: No OAuth2, API key query, or other authentication schemes are documented.\ndocs: https://docs.shortimize.com/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/shortimize-com/authentication/shortimize-com-authentication.yml
summary_line: 1 scheme
tags:
- Video Analytics
- Marketing
- Social Media
- Software-as-a-Service
- Dashboards
---
