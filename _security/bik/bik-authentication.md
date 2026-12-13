---
anonymous_access: false
api_key_in: []
api_specs:
- filename: bik-openapi-generated.yml
  format: yaml
  label: BIK API
  slug: bik-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bik/openapi/_ae-authored/bik-openapi-generated.yml
auth_types: []
description: Authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: BIK Authentication
name_suffix: Authentication
oauth_flows: []
overview: BIK declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: BIK
provider_slug: bik
scheme_count: 1
schemes:
- evidence: 'All API requests must include the API key and secret as Basic Auth credentials in the following format: Username: KEY Password: SECRET'
  header: Authorization
  how_to_obtain: Generate a new API key and secret through the developer portal.
  location: header
  name: Basic Auth
  type: http-basic
slug: bik-authentication
source_filename: bik-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.bik.ai/docs/authentication/
source_yaml: "generated: '2026-12-10'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.bik.ai/docs/authentication/\nsources:\n- https://docs.bik.ai/docs/authentication/\n- https://help.bik.ai/en/articles/8755921-how-to-resolve-error-validating-access-token-issue-in-helpdesk.md\n- https://help.bik.ai/en/articles/8912240-prerequisites-for-onboarding-on-bik.md\ndescription: Authentication\nschemes:\n- type: http-basic\n  name: Basic Auth\n  evidence: 'All API requests must include the API key and secret as Basic Auth credentials in the following format: Username: KEY Password: SECRET'\n  location: header\n  header: Authorization\n  how_to_obtain: Generate a new API key and secret through the developer portal.\nnote: No OAuth2 or other authentication schemes are documented on the provided pages.\ndocs: https://docs.bik.ai/docs/authentication/\n"
source_yaml_url: https://artifacts.apis.io/bik/authentication/bik-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Commerce
- CRM
- AI Agents
- E-Commerce
---
