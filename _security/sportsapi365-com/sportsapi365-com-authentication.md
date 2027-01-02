---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sportsapi365-com-direct-openapi-generated.yml
  format: yaml
  label: Sports Api365 direct API
  slug: direct-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportsapi365-com/openapi/_ae-authored/sportsapi365-com-direct-openapi-generated.yml
- filename: sportsapi365-com-rapid-openapi-generated.yml
  format: yaml
  label: Sports Api365 rapid API
  slug: rapid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportsapi365-com/openapi/_ae-authored/sportsapi365-com-rapid-openapi-generated.yml
auth_types: []
description: Authentication for Sports Api365 Tennis API
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Sports Api365 Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sports Api365 declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Sports Api365
provider_slug: sportsapi365-com
scheme_count: 3
schemes:
- evidence: 'X-Gravitee-Api-Key: YOUR_API_KEY'
  header: X-Gravitee-Api-Key
  how_to_obtain: Get API key
  location: header
  name: X-Gravitee-Api-Key
  type: apiKey
- evidence: 'X-RapidAPI-Key: YOUR_RAPIDAPI_KEY'
  header: X-RapidAPI-Key
  how_to_obtain: Get API key
  location: header
  name: X-RapidAPI-Key
  type: apiKey
- evidence: 'X-RapidAPI-Host: tennis-api-atp-wta-itf.p.rapidapi.com'
  header: X-RapidAPI-Host
  how_to_obtain: Get API key
  location: header
  name: X-RapidAPI-Host
  type: apiKey
slug: sportsapi365-com-authentication
source_filename: sportsapi365-com-authentication.yml
source_heading: Authentication Profile
source_url: https://sportsapi365.com/docs/direct/tennis/guides/api-access
source_yaml: "generated: '2026-12-16'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://sportsapi365.com/docs/direct/tennis/guides/api-access\nsources:\n- https://sportsapi365.com/docs/direct/tennis/guides/api-access\n- https://sportsapi365.com/docs/direct/tennis/guides/getting-started\n- https://sportsapi365.com/docs/rapid/tennis/guides/getting-started\ndescription: Authentication for Sports Api365 Tennis API\nschemes:\n- type: apiKey\n  name: X-Gravitee-Api-Key\n  evidence: 'X-Gravitee-Api-Key: YOUR_API_KEY'\n  location: header\n  header: X-Gravitee-Api-Key\n  how_to_obtain: Get API key\n- type: apiKey\n  name: X-RapidAPI-Key\n  evidence: 'X-RapidAPI-Key: YOUR_RAPIDAPI_KEY'\n  location: header\n  header: X-RapidAPI-Key\n  how_to_obtain: Get API key\n- type: apiKey\n  name: X-RapidAPI-Host\n  evidence: 'X-RapidAPI-Host: tennis-api-atp-wta-itf.p.rapidapi.com'\n  location: header\n  header: X-RapidAPI-Host\n  how_to_obtain: Get API key\nnote: All authentication\
  \ schemes are API key based and are sent via HTTP headers.\ndocs: https://sportsapi365.com/docs/direct/tennis/guides/api-access\n"
source_yaml_url: https://artifacts.apis.io/sportsapi365-com/authentication/sportsapi365-com-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Sports
- Data
- Real-Time
---
