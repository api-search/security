---
anonymous_access: false
api_key_in: []
auth_types: []
description: SitePro provides a Bearer token obtained by POSTing username and password to the token endpoint.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SitePro Authentication
name_suffix: Authentication
oauth_flows: []
overview: SitePro declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SitePro
provider_slug: sitepro
scheme_count: 1
schemes:
- evidence: Create a Bearer Token
  flows:
  - client_credentials
  how_to_obtain: POST to the token endpoint with a JSON body containing "username" and "password".
  name: Bearer Token
  token_url: https://platform.sitepro.com/token
  type: oauth2
slug: sitepro-authentication
source_filename: sitepro-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.sitepro.com/docs/api/platform/post/token
source_yaml: "generated: '2026-12-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.sitepro.com/docs/api/platform/post/token\nsources:\n- https://developer.sitepro.com/docs/api/platform/post/token\ndescription: SitePro provides a Bearer token obtained by POSTing username and password to the token endpoint.\nschemes:\n- type: oauth2\n  name: Bearer Token\n  evidence: Create a Bearer Token\n  flows:\n  - client_credentials\n  token_url: https://platform.sitepro.com/token\n  how_to_obtain: POST to the token endpoint with a JSON body containing \"username\" and \"password\".\ndocs: https://developer.sitepro.com/docs/api/platform/post/token\n"
source_yaml_url: https://artifacts.apis.io/sitepro/authentication/sitepro-authentication.yml
summary_line: 1 scheme
tags:
- Industrial Automation
- Real-Time Control
- Infrastructure Management
- Remote Operations
---
