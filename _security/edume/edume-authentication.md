---
anonymous_access: false
api_key_in: []
api_specs:
- filename: edume-contents-api-openapi.yml
  format: yaml
  label: EduMe Contents API
  slug: edume-contents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edume/openapi/edume-contents-api-openapi.yml
- filename: edume-groups-and-teams-api-openapi.yml
  format: yaml
  label: EduMe Groups and Teams API
  slug: edume-groups-and-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edume/openapi/edume-groups-and-teams-api-openapi.yml
- filename: edume-seamless-links-api-openapi.yml
  format: yaml
  label: EduMe Seamless Links API
  slug: edume-seamless-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edume/openapi/edume-seamless-links-api-openapi.yml
- filename: edume-stats-api-openapi.yml
  format: yaml
  label: EduMe Stats API
  slug: edume-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edume/openapi/edume-stats-api-openapi.yml
- filename: edume-status-api-openapi.yml
  format: yaml
  label: EduMe Status API
  slug: edume-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edume/openapi/edume-status-api-openapi.yml
- filename: edume-tags-api-openapi.yml
  format: yaml
  label: EduMe Tags API
  slug: edume-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edume/openapi/edume-tags-api-openapi.yml
- filename: edume-users-api-openapi.yml
  format: yaml
  label: EduMe Users API
  slug: edume-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edume/openapi/edume-users-api-openapi.yml
auth_types: []
description: Authentication methods for eduMe API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: EduMe Authentication
name_suffix: Authentication
oauth_flows: []
overview: EduMe declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: EduMe
provider_slug: edume
scheme_count: 2
schemes:
- evidence: For all requests to the eduMe API, you should include this key in the `x-api-key` header.
  header: x-api-key
  how_to_obtain: You can access and manage your API keys from the admin panel.
  location: header
  name: apiKey
  type: apiKey
- evidence: The integration is based on Authorization Code based OAuth flow, and an additional API request required to get basic user information from your systems.
  how_to_obtain: Create an OAuth client (client_id and client_secret) in your identity provider and provide the login_url, get_token_url, and get_user_url to eduMe.
  name: OAuth2
  type: oauth2
slug: edume-authentication
source_filename: edume-authentication.yml
source_heading: Authentication Profile
source_url: https://developers.edume.com/guide/api/authentication/index.md
source_yaml: "generated: '2026-11-30'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developers.edume.com/guide/api/authentication/index.md\nsources:\n- https://developers.edume.com/guide/api/authentication/index.md\n- https://developers.edume.com/guide/api/authentication\n- https://help.edume.com/managing-users/setting-up-sso-authentication-for-learners\n- https://help.edume.com/setting-up-workday-oauth-sign-in-for-edume\ndescription: Authentication methods for eduMe API\nschemes:\n- type: apiKey\n  name: apiKey\n  evidence: For all requests to the eduMe API, you should include this key in the `x-api-key` header.\n  location: header\n  header: x-api-key\n  how_to_obtain: You can access and manage your API keys from the admin panel.\n- type: oauth2\n  name: OAuth2\n  evidence: The integration is based on Authorization Code based OAuth flow, and an additional API request required to get basic user information\n    from your systems.\n  how_to_obtain: Create\
  \ an OAuth client (client_id and client_secret) in your identity provider and provide the login_url, get_token_url, and\n    get_user_url to eduMe.\ndocs: https://developers.edume.com/guide/api/authentication/index.md\n"
source_yaml_url: https://artifacts.apis.io/edume/authentication/edume-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Learning
- Mobile
- Training
- Workforce
---
