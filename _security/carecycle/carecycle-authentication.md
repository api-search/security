---
anonymous_access: false
api_key_in: []
api_specs:
- filename: carecycle-openapi-generated.yml
  format: yaml
  label: careCycle API
  slug: carecycle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carecycle/openapi/_ae-authored/carecycle-openapi-generated.yml
auth_types: []
description: 'All API requests require authentication using an API key. Keys start with cc_. Include your API key in the x-api-key header: x-api-key: YOUR_API_KEY'
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: careCycle Authentication
name_suffix: Authentication
oauth_flows: []
overview: careCycle declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: careCycle
provider_slug: carecycle
scheme_count: 1
schemes:
- evidence: 'All API requests require authentication using an API key. Keys start with cc_. Include your API key in the x-api-key header: x-api-key: YOUR_API_KEY'
  header: x-api-key
  how_to_obtain: 'API keys for production use can be generated from the Developer Dashboard: Log in and navigate to the API Keys page, click Create API Key, give your key a descriptive name and select the exact capabilities it needs, then copy and securely store your API key.'
  location: header
  name: API Key
  type: apiKey
slug: carecycle-authentication
source_filename: carecycle-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.carecycle.ai/docs/api-reference/authentication
source_yaml: "generated: '2026-12-13'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.carecycle.ai/docs/api-reference/authentication\nsources:\n- https://docs.carecycle.ai/docs/api-reference/authentication\ndescription: 'All API requests require authentication using an API key. Keys start with cc_. Include your API key in the x-api-key header: x-api-key:\n  YOUR_API_KEY'\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: 'All API requests require authentication using an API key. Keys start with cc_. Include your API key in the x-api-key header: x-api-key:\n    YOUR_API_KEY'\n  location: header\n  header: x-api-key\n  how_to_obtain: 'API keys for production use can be generated from the Developer Dashboard: Log in and navigate to the API Keys page, click Create\n    API Key, give your key a descriptive name and select the exact capabilities it needs, then copy and securely store your API key.'\ndocs: https://docs.carecycle.ai/docs/api-reference/authentication\n"
source_yaml_url: https://artifacts.apis.io/carecycle/authentication/carecycle-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Healthcare
- Medicare
- Voice Assistant
---
