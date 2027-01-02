---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: university-of-illinois-urbana-champaign-services-api-openapi.yml
  format: yaml
  label: Rokwire Core Building Block API
  slug: rokwire-core-building-block
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-illinois-urbana-champaign/openapi/university-of-illinois-urbana-champaign-services-api-openapi.yml
- filename: university-of-illinois-urbana-champaign-client-api-openapi.yml
  format: yaml
  label: Rokwire Gateway Building Block API
  slug: rokwire-gateway-building-block
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-illinois-urbana-champaign/openapi/university-of-illinois-urbana-champaign-client-api-openapi.yml
- filename: university-of-illinois-urbana-champaign-app-configuration-api-openapi.yml
  format: yaml
  label: University of Illinois Urbana-Champaign App Configuration API
  slug: university-of-illinois-urbana-champaign-app-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-illinois-urbana-champaign/openapi/university-of-illinois-urbana-champaign-app-configuration-api-openapi.yml
- filename: university-of-illinois-urbana-champaign-capabilities-api-openapi.yml
  format: yaml
  label: University of Illinois Urbana-Champaign Capabilities API
  slug: university-of-illinois-urbana-champaign-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-illinois-urbana-champaign/openapi/university-of-illinois-urbana-champaign-capabilities-api-openapi.yml
- filename: university-of-illinois-urbana-champaign-catalog-api-openapi.yml
  format: yaml
  label: University of Illinois Urbana-Champaign Catalog API
  slug: university-of-illinois-urbana-champaign-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-illinois-urbana-champaign/openapi/university-of-illinois-urbana-champaign-catalog-api-openapi.yml
- filename: university-of-illinois-urbana-champaign-contributions-api-openapi.yml
  format: yaml
  label: University of Illinois Urbana-Champaign Contributions API
  slug: university-of-illinois-urbana-champaign-contributions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-illinois-urbana-champaign/openapi/university-of-illinois-urbana-champaign-contributions-api-openapi.yml
- filename: university-of-illinois-urbana-champaign-schedule-api-openapi.yml
  format: yaml
  label: University of Illinois Urbana-Champaign Schedule API
  slug: university-of-illinois-urbana-champaign-schedule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-illinois-urbana-champaign/openapi/university-of-illinois-urbana-champaign-schedule-api-openapi.yml
- filename: university-of-illinois-urbana-champaign-talents-api-openapi.yml
  format: yaml
  label: University of Illinois Urbana-Champaign Talents API
  slug: university-of-illinois-urbana-champaign-talents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-illinois-urbana-champaign/openapi/university-of-illinois-urbana-champaign-talents-api-openapi.yml
- filename: university-of-illinois-urbana-champaign-admin-api-openapi.yml
  format: yaml
  label: University of Illinois Urbana-Champaign Admin API
  slug: university-of-illinois-urbana-champaign-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-illinois-urbana-champaign/openapi/university-of-illinois-urbana-champaign-admin-api-openapi.yml
- filename: university-of-illinois-urbana-champaign-bbs-api-openapi.yml
  format: yaml
  label: University of Illinois Urbana-Champaign BBs API
  slug: university-of-illinois-urbana-champaign-bbs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-illinois-urbana-champaign/openapi/university-of-illinois-urbana-champaign-bbs-api-openapi.yml
- filename: university-of-illinois-urbana-champaign-system-api-openapi.yml
  format: yaml
  label: University of Illinois Urbana-Champaign System API
  slug: university-of-illinois-urbana-champaign-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-illinois-urbana-champaign/openapi/university-of-illinois-urbana-champaign-system-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: derived
name: University of Illinois Urbana-Champaign Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: University of Illinois Urbana-Champaign secures its APIs with apiKey, http, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: University of Illinois Urbana-Champaign
provider_slug: university-of-illinois-urbana-champaign
scheme_count: 3
schemes:
- bearerFormat: JWT
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/university-of-illinois-urbana-champaign-admin-api-openapi.yml
  - openapi/university-of-illinois-urbana-champaign-bbs-api-openapi.yml
  - openapi/university-of-illinois-urbana-champaign-client-api-openapi.yml
  - openapi/university-of-illinois-urbana-champaign-default-api-openapi.yml
  - openapi/university-of-illinois-urbana-champaign-enc-api-openapi.yml
  - openapi/university-of-illinois-urbana-champaign-rokwire-app-config-api-openapi.yml
  - openapi/university-of-illinois-urbana-champaign-services-api-openapi.yml
  - openapi/university-of-illinois-urbana-champaign-system-api-openapi.yml
  - openapi/university-of-illinois-urbana-champaign-third-party-services-api-openapi.yml
  - openapi/university-of-illinois-urbana-champaign-tps-api-openapi.yml
  - openapi/university-of-illinois-urbana-champaign-ui-api-openapi.yml
  - openapi/university-of-illinois-urbana-champaign-version-api-openapi.yml
  - openapi/university-of-illinois-urbana-champaign-well-known-api-openapi.yml
  type: http
- description: Each client version has unique API key (e.g., "c6befa22-50a6-4403-a8fc-378c9719743b"). For API endpoints that do not require user authentication, the ROKWIRE-API-KEY header must contain an API key corresponding to a supported client.
  in: header
  name: ApiKeyAuth
  parameter: ROKWIRE-API-KEY
  sources:
  - openapi/university-of-illinois-urbana-champaign-rokwire-app-config-api-openapi.yml
  - openapi/university-of-illinois-urbana-champaign-rokwire-contributions-api-openapi.yml
  type: apiKey
- description: The client must send a unexpired GitHub OAuth2 access_token in the Authorization header when making requests to API endpoints that require GitHub authentication.
  flows:
  - authorizationUrl: https://github.com/login/oauth/authorize
    flow: authorizationCode
    scopes: 0
    tokenUrl: https://github.com/login/oauth/access_token
  name: GitHubAuth
  sources:
  - openapi/university-of-illinois-urbana-champaign-rokwire-contributions-api-openapi.yml
  type: oauth2
slug: university-of-illinois-urbana-champaign-authentication
source_filename: university-of-illinois-urbana-champaign-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/university-of-illinois-urbana-champaign-admin-api-openapi.yml, openapi/university-of-illinois-urbana-champaign-bbs-api-openapi.yml,\n  openapi/university-of-illinois-urbana-champaign-client-api-openapi.yml, openapi/university-of-illinois-urbana-champaign-default-api-openapi.yml,\n  openapi/university-of-illinois-urbana-champaign-enc-api-openapi.yml, openapi/university-of-illinois-urbana-champaign-rokwire-app-config-api-openapi.yml,\n  openapi/university-of-illinois-urbana-champaign-rokwire-contributions-api-openapi.yml, openapi/university-of-illinois-urbana-champaign-services-api-openapi.yml,\n  openapi/university-of-illinois-urbana-champaign-system-api-openapi.yml, openapi/university-of-illinois-urbana-champaign-third-party-services-api-openapi.yml,\n  openapi/university-of-illinois-urbana-champaign-tps-api-openapi.yml, openapi/university-of-illinois-urbana-champaign-ui-api-openapi.yml\n  ...\nsummary:\n  types:\n \
  \ - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  sources:\n  - openapi/university-of-illinois-urbana-champaign-admin-api-openapi.yml\n  - openapi/university-of-illinois-urbana-champaign-bbs-api-openapi.yml\n  - openapi/university-of-illinois-urbana-champaign-client-api-openapi.yml\n  - openapi/university-of-illinois-urbana-champaign-default-api-openapi.yml\n  - openapi/university-of-illinois-urbana-champaign-enc-api-openapi.yml\n  - openapi/university-of-illinois-urbana-champaign-rokwire-app-config-api-openapi.yml\n  - openapi/university-of-illinois-urbana-champaign-services-api-openapi.yml\n  - openapi/university-of-illinois-urbana-champaign-system-api-openapi.yml\n  - openapi/university-of-illinois-urbana-champaign-third-party-services-api-openapi.yml\n  - openapi/university-of-illinois-urbana-champaign-tps-api-openapi.yml\n  - openapi/university-of-illinois-urbana-champaign-ui-api-openapi.yml\n\
  \  - openapi/university-of-illinois-urbana-champaign-version-api-openapi.yml\n  - openapi/university-of-illinois-urbana-champaign-well-known-api-openapi.yml\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: ROKWIRE-API-KEY\n  description: Each client version has unique API key (e.g., \"c6befa22-50a6-4403-a8fc-378c9719743b\").\n    For API endpoints that do not require user authentication, the ROKWIRE-API-KEY header must\n    contain an API key corresponding to a supported client.\n  sources:\n  - openapi/university-of-illinois-urbana-champaign-rokwire-app-config-api-openapi.yml\n  - openapi/university-of-illinois-urbana-champaign-rokwire-contributions-api-openapi.yml\n- name: GitHubAuth\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://github.com/login/oauth/authorize\n    tokenUrl: https://github.com/login/oauth/access_token\n    scopes: 0\n  description: The client must send a unexpired GitHub OAuth2 access_token in the Authorization\n\
  \    header when making requests to API endpoints that require GitHub authentication.\n  sources:\n  - openapi/university-of-illinois-urbana-champaign-rokwire-contributions-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/university-of-illinois-urbana-champaign/authentication/university-of-illinois-urbana-champaign-authentication.yml
summary_line: apiKey/http/oauth2 · 3 schemes
tags:
- University
- Higher Education
- Education
- Public Research University
- United States
- Illinois
- Big Ten
- Land-Grant University
- Course Catalog
- Research Data
- Research Repository
- Open Data
- Identity Federation
- OAI-PMH
- Library
- Research Computing
- Open Source
---
