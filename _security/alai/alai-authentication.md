---
anonymous_access: false
api_key_in: []
api_specs:
- filename: alai-external-api-api-openapi.yml
  format: yaml
  label: Alai External API
  slug: alai-external-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alai/openapi/alai-external-api-api-openapi.yml
- filename: alai-modern-slides-api-api-openapi.yml
  format: yaml
  label: Alai Modern Slides API
  slug: alai-modern-slides-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alai/openapi/alai-modern-slides-api-api-openapi.yml
auth_types: []
description: Alai API uses a Bearer token sent in the Authorization header for all requests.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Alai Authentication
name_suffix: Authentication
oauth_flows: []
overview: Alai declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Alai
provider_slug: alai
scheme_count: 1
schemes:
- evidence: 'All requests require a Bearer token in the `Authorization` header:'
  header: Authorization
  how_to_obtain: Get an API key from your account settings at app.getalai.com
  location: header
  name: BearerAuth
  type: http-bearer
slug: alai-authentication
source_filename: alai-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.getalai.com/modern/ping.md
source_yaml: "generated: '2026-12-08'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.getalai.com/modern/ping.md\nsources:\n- https://docs.getalai.com/modern/ping.md\n- https://docs.getalai.com/api/introduction.md\ndescription: Alai API uses a Bearer token sent in the Authorization header for all requests.\nschemes:\n- type: http-bearer\n  name: BearerAuth\n  evidence: 'All requests require a Bearer token in the `Authorization` header:'\n  location: header\n  header: Authorization\n  how_to_obtain: Get an API key from your account settings at app.getalai.com\nnote: No OAuth2, apiKey, or other authentication schemes are documented.\ndocs: https://docs.getalai.com/modern/ping.md\n"
source_yaml_url: https://artifacts.apis.io/alai/authentication/alai-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Presentation
- Software-as-a-Service
- Productivity
- Design
---
