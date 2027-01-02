---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rightfoot-general-availability-api-openapi.yml
  format: yaml
  label: Rightfoot General Availability API
  slug: rightfoot-general-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightfoot/openapi/rightfoot-general-availability-api-openapi.yml
- filename: rightfoot-in-development-api-openapi.yml
  format: yaml
  label: Rightfoot In Development API
  slug: rightfoot-in-development-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightfoot/openapi/rightfoot-in-development-api-openapi.yml
auth_types: []
description: Authentication schemes for Rightfoot API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Rightfoot Authentication
name_suffix: Authentication
oauth_flows: []
overview: Rightfoot declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Rightfoot
provider_slug: rightfoot
scheme_count: 1
schemes:
- evidence: Authentication to the API is performed via Bearer Token Authentication. Provide your API key as the bearer token in the Authorization header.
  header: Authorization
  location: header
  name: BearerAuth
  type: http-bearer
slug: rightfoot-authentication
source_filename: rightfoot-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.rightfoot.com/authentication.md
source_yaml: "generated: '2026-12-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.rightfoot.com/authentication.md\nsources:\n- https://docs.rightfoot.com/authentication.md\n- https://docs.rightfoot.com/quickstart.md\ndescription: Authentication schemes for Rightfoot API\nschemes:\n- type: http-bearer\n  name: BearerAuth\n  evidence: Authentication to the API is performed via Bearer Token Authentication. Provide your API key as the bearer token in the Authorization\n    header.\n  location: header\n  header: Authorization\ndocs: https://docs.rightfoot.com/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/rightfoot/authentication/rightfoot-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Fintech
- Payments
- Lender Tools
- Real-Time Data
---
