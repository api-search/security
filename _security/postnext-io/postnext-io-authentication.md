---
anonymous_access: false
api_key_in: []
api_specs:
- filename: postnext-io-account-api-openapi.yml
  format: yaml
  label: PostNext Account API
  slug: postnext-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postnext-io/openapi/postnext-io-account-api-openapi.yml
- filename: postnext-io-analytics-api-openapi.yml
  format: yaml
  label: PostNext Analytics API
  slug: postnext-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postnext-io/openapi/postnext-io-analytics-api-openapi.yml
- filename: postnext-io-connections-api-openapi.yml
  format: yaml
  label: PostNext Connections API
  slug: postnext-io-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postnext-io/openapi/postnext-io-connections-api-openapi.yml
- filename: postnext-io-media-api-openapi.yml
  format: yaml
  label: PostNext Media API
  slug: postnext-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postnext-io/openapi/postnext-io-media-api-openapi.yml
- filename: postnext-io-posts-api-openapi.yml
  format: yaml
  label: PostNext Posts API
  slug: postnext-io-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postnext-io/openapi/postnext-io-posts-api-openapi.yml
auth_types: []
description: PostNext uses a simple API key authentication.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: PostNext Authentication
name_suffix: Authentication
oauth_flows: []
overview: PostNext declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: PostNext
provider_slug: postnext-io
scheme_count: 1
schemes:
- evidence: Send it in the x-api-key header with every request to https://api-app.postnext.io.
  header: x-api-key
  how_to_obtain: Your API key is in Account settings under API keys.
  location: header
  name: API Key
  type: apiKey
slug: postnext-io-authentication
source_filename: postnext-io-authentication.yml
source_heading: Authentication Profile
source_url: https://postnext.io/docs/integrations/api-keys
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://postnext.io/docs/integrations/api-keys\nsources:\n- https://postnext.io/docs/integrations/api-keys\n- https://postnext.io/docs/guides\n- https://postnext.io/docs\ndescription: PostNext uses a simple API key authentication.\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: Send it in the x-api-key header with every request to https://api-app.postnext.io.\n  location: header\n  header: x-api-key\n  how_to_obtain: Your API key is in Account settings under API keys.\nnote: No OAuth2 or other authentication schemes are documented on the provided pages.\ndocs: https://postnext.io/docs/integrations/api-keys\n"
source_yaml_url: https://artifacts.apis.io/postnext-io/authentication/postnext-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Social Media
- Artificial Intelligence
- Scheduling
- Automation
---
