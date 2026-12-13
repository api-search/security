---
anonymous_access: false
api_key_in: []
api_specs:
- filename: flex-financial-services-openapi-generated.yml
  format: yaml
  label: Flex Financial Services API
  slug: flex-financial-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flex-financial-services/openapi/_ae-authored/flex-financial-services-openapi-generated.yml
auth_types: []
description: Authentication methods as documented on Flex API pages.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Flex Financial Services Authentication
name_suffix: Authentication
oauth_flows: []
overview: Flex Financial Services declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Flex Financial Services
provider_slug: flex-financial-services
scheme_count: 1
schemes:
- evidence: 'Send your API key in the Authorization header: Authorization: Bearer <YOUR_API_KEY>'
  header: Authorization
  how_to_obtain: An organization administrator can create a key in Settings → API keys, then copy the full key (prefix.secret) when it appears.
  location: header
  name: Bearer
  type: http-bearer
slug: flex-financial-services-authentication
source_filename: flex-financial-services-authentication.yml
source_heading: Authentication Profile
source_url: https://api.flex.one/docs/get-started/authentication/
source_yaml: "generated: '2026-12-01'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://api.flex.one/docs/get-started/authentication/\nsources:\n- https://api.flex.one/docs/get-started/authentication/\n- https://developer.flex.one/#getting-started\n- https://developer.flex.one/\ndescription: Authentication methods as documented on Flex API pages.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Send your API key in the Authorization header: Authorization: Bearer <YOUR_API_KEY>'\n  location: header\n  header: Authorization\n  how_to_obtain: An organization administrator can create a key in Settings → API keys, then copy the full key (prefix.secret) when it appears.\nnote: No OAuth2, apiKey, or other authentication schemes are described on the provided pages.\ndocs: https://api.flex.one/docs/get-started/authentication/\n"
source_yaml_url: https://artifacts.apis.io/flex-financial-services/authentication/flex-financial-services-authentication.yml
summary_line: 1 scheme
tags:
- Fintech
- Payments
- Cash Management
- Treasury
- Financial Data Analytics
- Enterprise
---
