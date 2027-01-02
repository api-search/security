---
anonymous_access: false
api_key_in: []
api_specs:
- filename: equalidentity-business-api-openapi.yml
  format: yaml
  label: Equalidentity Business API
  slug: equalidentity-business-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/equalidentity/openapi/equalidentity-business-api-openapi.yml
- filename: equalidentity-ie-api-openapi.yml
  format: yaml
  label: Equalidentity Ie API
  slug: equalidentity-ie-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/equalidentity/openapi/equalidentity-ie-api-openapi.yml
- filename: equalidentity-new-endpoint-1-api-openapi.yml
  format: yaml
  label: Equalidentity New Endpoint 1 API
  slug: equalidentity-new-endpoint-1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/equalidentity/openapi/equalidentity-new-endpoint-1-api-openapi.yml
- filename: equalidentity-new-endpoint-api-openapi.yml
  format: yaml
  label: Equalidentity New Endpoint API
  slug: equalidentity-new-endpoint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/equalidentity/openapi/equalidentity-new-endpoint-api-openapi.yml
- filename: equalidentity-sdk-api-openapi.yml
  format: yaml
  label: Equalidentity SDK API
  slug: equalidentity-sdk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/equalidentity/openapi/equalidentity-sdk-api-openapi.yml
auth_types: []
description: Authentication schemes for Equalidentity APIs
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Equalidentity Authentication
name_suffix: Authentication
oauth_flows: []
overview: Equalidentity declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Equalidentity
provider_slug: equalidentity
scheme_count: 1
schemes:
- evidence: All Equal APIs rely on the Basic Authentication header for Authenticating.
  header: Authorization
  how_to_obtain: At the time of onboarding Equal will create and share `client_id` and `client_secret` for your integration.
  location: header
  name: Basic
  type: http-basic
slug: equalidentity-authentication
source_filename: equalidentity-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.equal.in/reference/authentication.md
source_yaml: "generated: '2026-12-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.equal.in/reference/authentication.md\nsources:\n- https://developer.equal.in/reference/authentication.md\n- https://developer.equal.in/reference/getting-started-with-your-api.md\ndescription: Authentication schemes for Equalidentity APIs\nschemes:\n- type: http-basic\n  name: Basic\n  evidence: All Equal APIs rely on the Basic Authentication header for Authenticating.\n  location: header\n  header: Authorization\n  how_to_obtain: At the time of onboarding Equal will create and share `client_id` and `client_secret` for your integration.\ndocs: https://developer.equal.in/reference/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/equalidentity/authentication/equalidentity-authentication.yml
summary_line: 1 scheme
tags:
- Data Sharing
- Financial Services
- Employee Verification
- Identity Verification
- Account Aggregator
- AI Analytics
---
