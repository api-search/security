---
anonymous_access: false
api_key_in: []
api_specs:
- filename: reshape-biotech-exports-api-openapi.yml
  format: yaml
  label: Reshape Biotech Exports API
  slug: reshape-biotech-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reshape-biotech/openapi/reshape-biotech-exports-api-openapi.yml
- filename: reshape-biotech-groups-api-openapi.yml
  format: yaml
  label: Reshape Biotech Groups API
  slug: reshape-biotech-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reshape-biotech/openapi/reshape-biotech-groups-api-openapi.yml
- filename: reshape-biotech-live-api-openapi.yml
  format: yaml
  label: Reshape Biotech Live API
  slug: reshape-biotech-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reshape-biotech/openapi/reshape-biotech-live-api-openapi.yml
- filename: reshape-biotech-openapi-json-api-openapi.yml
  format: yaml
  label: Reshape Biotech Openapi.json API
  slug: reshape-biotech-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reshape-biotech/openapi/reshape-biotech-openapi-json-api-openapi.yml
- filename: reshape-biotech-organisms-api-openapi.yml
  format: yaml
  label: Reshape Biotech Organisms API
  slug: reshape-biotech-organisms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reshape-biotech/openapi/reshape-biotech-organisms-api-openapi.yml
- filename: reshape-biotech-ready-api-openapi.yml
  format: yaml
  label: Reshape Biotech Ready API
  slug: reshape-biotech-ready-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reshape-biotech/openapi/reshape-biotech-ready-api-openapi.yml
- filename: reshape-biotech-reshape-biotech-api-api-openapi.yml
  format: yaml
  label: Reshape Biotech Reshape Biotech API
  slug: reshape-biotech-reshape-biotech-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reshape-biotech/openapi/reshape-biotech-reshape-biotech-api-api-openapi.yml
- filename: reshape-biotech-tags-api-openapi.yml
  format: yaml
  label: Reshape Biotech Tags API
  slug: reshape-biotech-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reshape-biotech/openapi/reshape-biotech-tags-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Reshape Biotech Authentication
name_suffix: Authentication
oauth_flows: []
overview: Reshape Biotech secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Reshape Biotech
provider_slug: reshape-biotech
scheme_count: 1
schemes:
- description: API key sent as an HTTP bearer token; the access token is scoped to the entire organization.
  name: Bearer
  scheme: bearer
  sources:
  - openapi/reshape-biotech-openapi.yml
  type: http
slug: reshape-biotech-authentication
source_filename: reshape-biotech-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- openapi/reshape-biotech-openapi.yml\n- https://support.reshapebiotech.com/en/articles/12889422-getting-started-with-the-reshape-api\nsummary:\n  types:\n  - http\nschemes:\n- name: Bearer\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/reshape-biotech-openapi.yml\n  description: API key sent as an HTTP bearer token; the access token is scoped to the entire organization.\ndocs: https://support.reshapebiotech.com/en/articles/12889422-getting-started-with-the-reshape-api\nonboarding:\n  self_serve: false\n  text: You can get in touch with your customer consultant that will share your organization's key in a safe way.\nweb_sso:\n  note: The Discovery web app supports SAML SSO with JIT provisioning (no SCIM); this is for user login, not API access.\n  docs: https://support.reshapebiotech.com/en/articles/12798391-how-to-set-up-saml-sso-for-your-organization\n"
source_yaml_url: https://artifacts.apis.io/reshape-biotech/authentication/reshape-biotech-authentication.yml
summary_line: http · 1 scheme
tags:
- Microbiology
- Lab Automation
- Artificial Intelligence
- Quality Control
- Imaging
- Incubator
- Agriculture
- Food and Beverage
---
