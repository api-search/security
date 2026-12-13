---
anonymous_access: false
api_key_in: []
api_specs:
- filename: peppyrus-message-api-openapi.yml
  format: yaml
  label: Peppyrus Message API
  slug: peppyrus-message-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peppyrus/openapi/peppyrus-message-api-openapi.yml
- filename: peppyrus-organization-api-openapi.yml
  format: yaml
  label: Peppyrus Organization API
  slug: peppyrus-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peppyrus/openapi/peppyrus-organization-api-openapi.yml
- filename: peppyrus-peppol-api-openapi.yml
  format: yaml
  label: Peppyrus Peppol API
  slug: peppyrus-peppol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peppyrus/openapi/peppyrus-peppol-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Peppyrus Authentication
name_suffix: Authentication
oauth_flows: []
overview: Peppyrus declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Peppyrus
provider_slug: peppyrus
scheme_count: 1
schemes:
- description: API key authentication via X-Api-Key header.
  in: header
  name: X-Api-Key
  type: apiKey
slug: peppyrus-authentication
source_filename: peppyrus-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-10-27'\nmethod: derived\nsource: openapi/peppyrus-openapi.json\nschemes:\n  - type: apiKey\n    name: X-Api-Key\n    in: header\n    description: API key authentication via X-Api-Key header.\n"
source_yaml_url: https://artifacts.apis.io/peppyrus/authentication/peppyrus-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Peppol
- E-Invoicing
- Free
---
