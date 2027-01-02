---
anonymous_access: false
api_key_in: []
api_specs:
- filename: solink-cameras-api-openapi.yml
  format: yaml
  label: Solink Cameras API
  slug: solink-cameras-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solink/openapi/solink-cameras-api-openapi.yml
- filename: solink-devices-api-openapi.yml
  format: yaml
  label: Solink Devices API
  slug: solink-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solink/openapi/solink-devices-api-openapi.yml
- filename: solink-events-api-openapi.yml
  format: yaml
  label: Solink Events API
  slug: solink-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solink/openapi/solink-events-api-openapi.yml
- filename: solink-oauth-api-openapi.yml
  format: yaml
  label: Solink OAuth API
  slug: solink-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solink/openapi/solink-oauth-api-openapi.yml
- filename: solink-reports-api-openapi.yml
  format: yaml
  label: Solink Reports API
  slug: solink-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solink/openapi/solink-reports-api-openapi.yml
- filename: solink-sites-api-openapi.yml
  format: yaml
  label: Solink Sites API
  slug: solink-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solink/openapi/solink-sites-api-openapi.yml
- filename: solink-video-api-openapi.yml
  format: yaml
  label: Solink Video API
  slug: solink-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solink/openapi/solink-video-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Solink Authentication
name_suffix: Authentication
oauth_flows: []
overview: Solink declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Solink
provider_slug: solink
scheme_count: 2
schemes:
- evidence: 'x-api-key: Your unique API key assigned to your organization.'
  header: x-api-key
  how_to_obtain: Reach out to your Customer Success representative (existing customer) or fill out the partner request form.
  location: header
  name: x-api-key
  type: apiKey
- evidence: These credentials are required to obtain an access token, which will be used to authenticate your API requests.
  flows:
  - client_credentials
  how_to_obtain: Use the client_id and client_secret (provided with the API key) to POST to the token endpoint.
  name: Solink OAuth2
  token_url: https://api-prod-us-west-2.solinkcloud.com/v2/oauth/token
  type: oauth2
slug: solink-authentication
source_filename: solink-authentication.yml
source_heading: Authentication Profile
source_url: https://apidocs.solink.com/reference/authentication.md
source_yaml: "generated: '2026-12-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://apidocs.solink.com/reference/authentication.md\nsources:\n- https://apidocs.solink.com/reference/authentication.md\n- https://help.solink.com/developers/getting-started/authentication\n- https://help.solink.com/developers/api-reference/token\n- https://apidocs.solink.com/reference/authentication\nschemes:\n- type: apiKey\n  name: x-api-key\n  evidence: 'x-api-key: Your unique API key assigned to your organization.'\n  location: header\n  header: x-api-key\n  how_to_obtain: Reach out to your Customer Success representative (existing customer) or fill out the partner request form.\n- type: oauth2\n  name: Solink OAuth2\n  evidence: These credentials are required to obtain an access token, which will be used to authenticate your API requests.\n  flows:\n  - client_credentials\n  token_url: https://api-prod-us-west-2.solinkcloud.com/v2/oauth/token\n  how_to_obtain: Use the client_id\
  \ and client_secret (provided with the API key) to POST to the token endpoint.\ndocs: https://apidocs.solink.com/reference/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/solink/authentication/solink-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Video Surveillance
- Artificial Intelligence
- Analytics
- Security
---
