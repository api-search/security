---
anonymous_access: false
api_key_in: []
api_specs:
- filename: zenovay-com-openapi-generated.yml
  format: yaml
  label: Zenovay API
  slug: zenovay-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zenovay-com/openapi/_ae-authored/zenovay-com-openapi-generated.yml
auth_types: []
description: Zenovay API authentication uses API keys.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Zenovay Authentication
name_suffix: Authentication
oauth_flows: []
overview: Zenovay declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Zenovay
provider_slug: zenovay-com
scheme_count: 2
schemes:
- evidence: 'Include your API key in the X-API-Key header of every request:'
  header: X-API-Key
  how_to_obtain: Create a personal or workspace API key in Settings → Security → API keys and copy the generated key.
  location: header
  name: X-API-Key
  type: apiKey
- evidence: 'As an alternative to the X-API-Key header, you can authenticate using the standard Authorization: Bearer header:'
  header: Authorization
  how_to_obtain: Create a personal or workspace API key in Settings → Security → API keys and use it as the bearer token.
  location: header
  name: Authorization
  type: http-bearer
slug: zenovay-com-authentication
source_filename: zenovay-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.zenovay.com/en/api/authentication/
source_yaml: "generated: '2026-11-29'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.zenovay.com/en/api/authentication/\nsources:\n- https://docs.zenovay.com/en/api/authentication/\n- https://docs.zenovay.com/en/guides/sso-setup/\n- https://help.zenovay.com/en/article/oauth-oidc-setup/\n- https://help.zenovay.com/en/article/authentication/\ndescription: Zenovay API authentication uses API keys.\nschemes:\n- type: apiKey\n  name: X-API-Key\n  evidence: 'Include your API key in the X-API-Key header of every request:'\n  location: header\n  header: X-API-Key\n  how_to_obtain: Create a personal or workspace API key in Settings → Security → API keys and copy the generated key.\n- type: http-bearer\n  name: Authorization\n  evidence: 'As an alternative to the X-API-Key header, you can authenticate using the standard Authorization: Bearer header:'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a personal or workspace API key in Settings\
  \ → Security → API keys and use it as the bearer token.\ndocs: https://docs.zenovay.com/en/api/authentication/\n"
source_yaml_url: https://artifacts.apis.io/zenovay-com/authentication/zenovay-com-authentication.yml
summary_line: 2 schemes
tags:
- Analytics
- Software-as-a-Service
- Revenue
- Startups
- Marketing
---
