---
anonymous_access: false
api_key_in: []
api_specs:
- filename: intuned-openapi-generated.yml
  format: yaml
  label: Intuned API
  slug: intuned-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intuned/openapi/_ae-authored/intuned-openapi-generated.yml
auth_types: []
description: Intuned uses an API key for authentication.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Intuned Authentication
name_suffix: Authentication
oauth_flows: []
overview: Intuned declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Intuned
provider_slug: intuned
scheme_count: 1
schemes:
- evidence: 'curl --request POST \ --url https://app.intuned.io/api/v1/workspace/{workspaceId}/projects/{projectName}/auth-sessions/create \ --header ''Content-Type: application/json'' \ --header ''x-api-key: <api-key>'' \ --data ''{ ... }'''
  header: x-api-key
  how_to_obtain: Create an API key in the Intuned dashboard and provide it in the 'x-api-key' header.
  location: header
  name: API Key
  type: apiKey
slug: intuned-authentication
source_filename: intuned-authentication.yml
source_heading: Authentication Profile
source_url: https://intunedhq.com/docs/main/02-features/auth-sessions
source_yaml: "generated: '2026-12-17'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://intunedhq.com/docs/main/02-features/auth-sessions\nsources:\n- https://intunedhq.com/docs/main/02-features/auth-sessions\n- https://intunedhq.com/docs/main/00-getting-started/quickstarts/auth-rpa\n- https://intunedhq.com/docs/main/00-getting-started/introduction\n- https://intunedhq.com/docs/main/00-getting-started/how-intuned-works\ndescription: Intuned uses an API key for authentication.\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: 'curl --request POST \\ --url https://app.intuned.io/api/v1/workspace/{workspaceId}/projects/{projectName}/auth-sessions/create \\ --header\n    ''Content-Type: application/json'' \\ --header ''x-api-key: <api-key>'' \\ --data ''{ ... }'''\n  location: header\n  header: x-api-key\n  how_to_obtain: Create an API key in the Intuned dashboard and provide it in the 'x-api-key' header.\nnote: No other authentication schemes (OAuth2, http-bearer,\
  \ etc.) are documented on the provided pages.\ndocs: https://intunedhq.com/docs/main/02-features/auth-sessions\n"
source_yaml_url: https://artifacts.apis.io/intuned/authentication/intuned-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Integration
- Artificial Intelligence
- Automation
- Web Scraping
---
