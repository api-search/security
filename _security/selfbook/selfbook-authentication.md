---
anonymous_access: false
api_key_in: []
api_specs:
- filename: selfbook-rest-api-openapi.yml
  format: yaml
  label: Selfbook Rest API
  slug: selfbook-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/selfbook/openapi/selfbook-rest-api-openapi.yml
auth_types: []
description: The Selfbook API is protected using Basic Authentication. You will need to pass the provided values using your unique user ID and password (user-id is your Partner Account ID, and user-password is your Partner API key). This token must be included in the authorization header of each request to ensure secure access.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Selfbook Authentication
name_suffix: Authentication
oauth_flows: []
overview: Selfbook declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Selfbook
provider_slug: selfbook
scheme_count: 1
schemes:
- evidence: The Selfbook API is protected using Basic Authentication. You will need to pass the provided values using your unique user ID and password (user-id is your Partner Account ID, and user-password is your Partner API key). This token must be included in the authorization header of each request to ensure secure access.
  header: Authorization
  how_to_obtain: Credentials are provided to you during the onboarding phase.
  location: header
  name: Basic
  type: http-basic
slug: selfbook-authentication
source_filename: selfbook-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.selfbook.com/api-reference/introduction.md
source_yaml: "generated: '2026-12-17'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.selfbook.com/api-reference/introduction.md\nsources:\n- https://docs.selfbook.com/api-reference/introduction.md\ndescription: The Selfbook API is protected using Basic Authentication. You will need to pass the provided values using your unique user ID and\n  password (user-id is your Partner Account ID, and user-password is your Partner API key). This token must be included in the authorization header\n  of each request to ensure secure access.\nschemes:\n- type: http-basic\n  name: Basic\n  evidence: The Selfbook API is protected using Basic Authentication. You will need to pass the provided values using your unique user ID and\n    password (user-id is your Partner Account ID, and user-password is your Partner API key). This token must be included in the authorization\n    header of each request to ensure secure access.\n  location: header\n  header: Authorization\n\
  \  how_to_obtain: Credentials are provided to you during the onboarding phase.\ndocs: https://docs.selfbook.com/api-reference/introduction.md\n"
source_yaml_url: https://artifacts.apis.io/selfbook/authentication/selfbook-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Hotels
- Payments
- Artificial Intelligence
- Distribution
---
