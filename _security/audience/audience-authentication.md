---
anonymous_access: false
api_key_in: []
api_specs:
- filename: audience-account-api-openapi.yml
  format: yaml
  label: Audience Account API
  slug: audience-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audience/openapi/audience-account-api-openapi.yml
- filename: audience-admin-api-openapi.yml
  format: yaml
  label: Audience Admin API
  slug: audience-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audience/openapi/audience-admin-api-openapi.yml
- filename: audience-qr-api-openapi.yml
  format: yaml
  label: Audience Qr API
  slug: audience-qr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audience/openapi/audience-qr-api-openapi.yml
- filename: audience-user-api-openapi.yml
  format: yaml
  label: Audience User API
  slug: audience-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audience/openapi/audience-user-api-openapi.yml
- filename: audience-version-api-openapi.yml
  format: yaml
  label: Audience Version API
  slug: audience-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audience/openapi/audience-version-api-openapi.yml
auth_types: []
description: Authentication methods for Audience API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Audience Authentication
name_suffix: Authentication
oauth_flows: []
overview: Audience declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Audience
provider_slug: audience
scheme_count: 2
schemes:
- evidence: Authenticates user's account through account ID + api_key
  header: x-api-key
  how_to_obtain: Provided by the account owner as the account API key.
  location: header
  name: x-api-key
  type: apiKey
- evidence: Admin's authorization token must be sent either as token through post body, or as header x-token .
  how_to_obtain: Provided in the response of the Get Admin Token endpoint.
  location: body
  name: token (body)
  type: apiKey
slug: audience-authentication
source_filename: audience-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.audience.io/reference/get-user-token
source_yaml: "generated: '2026-11-29'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.audience.io/reference/get-user-token\nsources:\n- https://developer.audience.io/reference/get-user-token\n- https://developer.audience.io/reference/get-admin-token\n- https://developer.audience.io/reference/verify-token\n- https://developer.audience.io/reference/getting-started-with-your-api\ndescription: Authentication methods for Audience API\nschemes:\n- type: apiKey\n  name: x-api-key\n  evidence: Authenticates user's account through account ID + api_key\n  location: header\n  header: x-api-key\n  how_to_obtain: Provided by the account owner as the account API key.\n- type: apiKey\n  name: token (body)\n  evidence: Admin's authorization token must be sent either as token through post body, or as header x-token .\n  location: body\n  how_to_obtain: Provided in the response of the Get Admin Token endpoint.\ndocs: https://developer.audience.io/reference/get-user-token\n\
  note: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/audience/authentication/audience-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Audiences
- Engagement
- Marketing
- Software-as-a-Service
---
