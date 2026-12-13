---
anonymous_access: false
api_key_in: []
api_specs:
- filename: valossa-com-jobs-api-openapi.yml
  format: yaml
  label: Valossa Jobs API
  slug: valossa-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valossa-com/openapi/valossa-com-jobs-api-openapi.yml
- filename: valossa-com-uploads-api-openapi.yml
  format: yaml
  label: Valossa Uploads API
  slug: valossa-com-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valossa-com/openapi/valossa-com-uploads-api-openapi.yml
auth_types: []
description: Authentication for Valossa Core API uses an API key.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Valossa Authentication
name_suffix: Authentication
oauth_flows: []
overview: Valossa declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Valossa
provider_slug: valossa-com
scheme_count: 3
schemes:
- evidence: All requests to the Valossa Core API require a valid API key.
  name: api_key
  type: apiKey
- evidence: 'Include the api_key field in the JSON request body:'
  location: body
  name: api_key
  type: apiKey
- evidence: 'Pass the api_key as a query parameter in the URL:'
  location: query
  name: api_key
  type: apiKey
slug: valossa-com-authentication
source_filename: valossa-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.valossa.com/getting-started/authentication/
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.valossa.com/getting-started/authentication/\nsources:\n- https://docs.valossa.com/getting-started/authentication/\n- https://docs.valossa.com/getting-started/core-concepts/\n- https://docs.valossa.com/getting-started/free-trial/\n- https://docs.valossa.com/getting-started/input-formats/\ndescription: Authentication for Valossa Core API uses an API key.\nschemes:\n- type: apiKey\n  name: api_key\n  evidence: All requests to the Valossa Core API require a valid API key.\n- type: apiKey\n  name: api_key\n  evidence: 'Include the api_key field in the JSON request body:'\n  location: body\n- type: apiKey\n  name: api_key\n  evidence: 'Pass the api_key as a query parameter in the URL:'\n  location: query\nnote: No OAuth, HTTP bearer, or other authentication schemes are documented.\ndocs: https://docs.valossa.com/getting-started/authentication/\n"
source_yaml_url: https://artifacts.apis.io/valossa-com/authentication/valossa-com-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Artificial Intelligence
- Video
- Analytics
- Media
---
