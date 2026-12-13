---
anonymous_access: false
api_key_in: []
api_specs:
- filename: repuso-com-connection-api-openapi.yml
  format: yaml
  label: Repuso Connection API
  slug: repuso-com-connection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/repuso-com/openapi/repuso-com-connection-api-openapi.yml
- filename: repuso-com-profiles-api-openapi.yml
  format: yaml
  label: Repuso Profiles API
  slug: repuso-com-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/repuso-com/openapi/repuso-com-profiles-api-openapi.yml
- filename: repuso-com-properties-api-openapi.yml
  format: yaml
  label: Repuso Properties API
  slug: repuso-com-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/repuso-com/openapi/repuso-com-properties-api-openapi.yml
- filename: repuso-com-reports-api-openapi.yml
  format: yaml
  label: Repuso Reports API
  slug: repuso-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/repuso-com/openapi/repuso-com-reports-api-openapi.yml
- filename: repuso-com-reviews-api-openapi.yml
  format: yaml
  label: Repuso Reviews API
  slug: repuso-com-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/repuso-com/openapi/repuso-com-reviews-api-openapi.yml
- filename: repuso-com-webhooks-api-openapi.yml
  format: yaml
  label: Repuso Webhooks API
  slug: repuso-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/repuso-com/openapi/repuso-com-webhooks-api-openapi.yml
auth_types: []
description: Authentication methods as published on Repuso developer pages.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Repuso Authentication
name_suffix: Authentication
oauth_flows: []
overview: Repuso declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Repuso
provider_slug: repuso-com
scheme_count: 1
schemes:
- evidence: 'Everything uses Basic auth: the password is your API key, the username stays empty ( -u :KEY ).'
  header: Authorization
  how_to_obtain: Get API key from the Repuso console (Get API key button).
  location: header
  name: Basic Auth
  type: http-basic
slug: repuso-com-authentication
source_filename: repuso-com-authentication.yml
source_heading: Authentication Profile
source_url: https://repuso.com/developers/console/
source_yaml: "generated: '2026-11-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://repuso.com/developers/console/\nsources:\n- https://repuso.com/developers/console/\n- https://repuso.com/developers/guides/\n- https://repuso.com/developers/integrations/claude-connector/\n- https://repuso.com/developers/guides/\ndescription: Authentication methods as published on Repuso developer pages.\nschemes:\n- type: http-basic\n  name: Basic Auth\n  evidence: 'Everything uses Basic auth: the password is your API key, the username stays empty ( -u :KEY ).'\n  location: header\n  header: Authorization\n  how_to_obtain: Get API key from the Repuso console (Get API key button).\ndocs: https://repuso.com/developers/console/\n"
source_yaml_url: https://artifacts.apis.io/repuso-com/authentication/repuso-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Reputation
- Reviews
- Widgets
---
