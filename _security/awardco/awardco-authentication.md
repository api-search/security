---
anonymous_access: false
api_key_in: []
api_specs:
- filename: awardco-openapi-generated.yml
  format: yaml
  label: Awardco API
  slug: awardco-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awardco/openapi/_ae-authored/awardco-openapi-generated.yml
auth_types: []
description: Awardco uses REST based web services to allow developers to interact with the Awardco platform. In order to use the Awardco API, an API key is needed and must be passed on each call. We require passing the API key as a request header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Awardco Authentication
name_suffix: Authentication
oauth_flows: []
overview: Awardco declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Awardco
provider_slug: awardco
scheme_count: 1
schemes:
- evidence: All API requests must include a valid API Key provided as a request header.
  header: apiKey
  how_to_obtain: A key will be provided to approved developers upon request.
  location: header
  name: apiKey
  type: apiKey
slug: awardco-authentication
source_filename: awardco-authentication.yml
source_heading: Authentication Profile
source_url: https://code.awardco.com/api#description/authentication
source_yaml: "generated: '2026-12-07'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://code.awardco.com/api#description/authentication\nsources:\n- https://code.awardco.com/api#description/authentication\n- https://code.awardco.com/api\ndescription: Awardco uses REST based web services to allow developers to interact with the Awardco platform. In order to use the Awardco API,\n  an API key is needed and must be passed on each call. We require passing the API key as a request header.\nschemes:\n- type: apiKey\n  name: apiKey\n  evidence: All API requests must include a valid API Key provided as a request header.\n  location: header\n  header: apiKey\n  how_to_obtain: A key will be provided to approved developers upon request.\ndocs: https://code.awardco.com/api#description/authentication\n"
source_yaml_url: https://artifacts.apis.io/awardco/authentication/awardco-authentication.yml
summary_line: 1 scheme
tags:
- Employee Recognition
- Rewards
- Engagement
- Human Resources
- Incentives
- Points
- Loyalty & Incentives
- Software-as-a-Service
- Employee Engagement
- Recognition
---
