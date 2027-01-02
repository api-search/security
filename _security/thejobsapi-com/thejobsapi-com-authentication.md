---
anonymous_access: false
api_key_in: []
api_specs:
- filename: thejobsapi-com-feeds-api-openapi.yml
  format: yaml
  label: The Jobs API Feeds API
  slug: thejobsapi-com-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thejobsapi-com/openapi/thejobsapi-com-feeds-api-openapi.yml
- filename: thejobsapi-com-organizations-api-openapi.yml
  format: yaml
  label: The Jobs API Organizations API
  slug: thejobsapi-com-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thejobsapi-com/openapi/thejobsapi-com-organizations-api-openapi.yml
- filename: thejobsapi-com-search-api-openapi.yml
  format: yaml
  label: The Jobs API Search API
  slug: thejobsapi-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thejobsapi-com/openapi/thejobsapi-com-search-api-openapi.yml
auth_types: []
description: Authentication schemes for The Jobs API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: The Jobs API Authentication
name_suffix: Authentication
oauth_flows: []
overview: The Jobs API declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: The Jobs API
provider_slug: thejobsapi-com
scheme_count: 2
schemes:
- evidence: 'Every request needs an API key. Send it in the Authorization header as a bearer token:'
  header: Authorization
  how_to_obtain: Create keys on the API keys page.
  location: header
  name: Authorization
  type: http-bearer
- evidence: 'The X-API-Key header is also accepted:'
  header: X-API-Key
  how_to_obtain: Create keys on the API keys page.
  location: header
  name: X-API-Key
  type: apiKey
slug: thejobsapi-com-authentication
source_filename: thejobsapi-com-authentication.yml
source_heading: Authentication Profile
source_url: https://thejobsapi.com/docs/authentication
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://thejobsapi.com/docs/authentication\nsources:\n- https://thejobsapi.com/docs/authentication\n- https://thejobsapi.com/docs\n- https://thejobsapi.com/docs/first-call\ndescription: Authentication schemes for The Jobs API\nschemes:\n- type: http-bearer\n  name: Authorization\n  evidence: 'Every request needs an API key. Send it in the Authorization header as a bearer token:'\n  location: header\n  header: Authorization\n  how_to_obtain: Create keys on the API keys page.\n- type: apiKey\n  name: X-API-Key\n  evidence: 'The X-API-Key header is also accepted:'\n  location: header\n  header: X-API-Key\n  how_to_obtain: Create keys on the API keys page.\ndocs: https://thejobsapi.com/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/thejobsapi-com/authentication/thejobsapi-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Job
- Employment
- Data
---
