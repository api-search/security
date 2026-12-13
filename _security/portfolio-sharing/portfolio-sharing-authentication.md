---
anonymous_access: false
api_key_in: []
api_specs:
- filename: portfolio-sharing-portfolios-api-openapi.yml
  format: yaml
  label: PortfolioSharing Portfolios API
  slug: portfolio-sharing-portfolios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portfolio-sharing/openapi/portfolio-sharing-portfolios-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: PortfolioSharing Authentication
name_suffix: Authentication
oauth_flows: []
overview: PortfolioSharing secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: PortfolioSharing
provider_slug: portfolio-sharing
scheme_count: 1
schemes:
- description: Personal API key created in the PortfolioSharing app.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/portfolio-sharing-openapi.json
  type: http
slug: portfolio-sharing-authentication
source_filename: portfolio-sharing-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: derived\nsource: openapi/portfolio-sharing-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: Personal API key created in the PortfolioSharing app.\n  sources:\n  - openapi/portfolio-sharing-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/portfolio-sharing/authentication/portfolio-sharing-authentication.yml
summary_line: http · 1 scheme
tags:
- Portfolio Tracker
- Investment App
- Financial Data
- Community Sharing
- Private Access
---
