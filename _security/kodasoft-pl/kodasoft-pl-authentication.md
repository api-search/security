---
anonymous_access: false
api_key_in: []
auth_types: []
description: 'Authenticate Opero API requests with a company API token (ek_ prefix) sent as Authorization: Bearer.'
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: KodaSoft Authentication
name_suffix: Authentication
oauth_flows: []
overview: KodaSoft declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: KodaSoft
provider_slug: kodasoft-pl
scheme_count: 1
schemes:
- evidence: Tokens start with ek_ and are sent in the Authorization header with the Bearer scheme.
  header: Authorization
  how_to_obtain: Create tokens in Opero on the Company API tokens page (user menu → Company settings → Company API tokens → Open settings).
  location: header
  name: Bearer
  type: http-bearer
slug: kodasoft-pl-authentication
source_filename: kodasoft-pl-authentication.yml
source_heading: Authentication Profile
source_url: https://www.kodasoft.pl/docs/pl/api/authentication
source_yaml: "generated: '2026-12-07'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.kodasoft.pl/docs/pl/api/authentication\nsources:\n- https://www.kodasoft.pl/docs/pl/api/authentication\n- https://www.kodasoft.pl/docs/en/api/authentication\n- https://www.kodasoft.pl/docs/pl/getting-started\n- https://www.kodasoft.pl/docs/en/getting-started\ndescription: 'Authenticate Opero API requests with a company API token (ek_ prefix) sent as Authorization: Bearer.'\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Tokens start with ek_ and are sent in the Authorization header with the Bearer scheme.\n  location: header\n  header: Authorization\n  how_to_obtain: Create tokens in Opero on the Company API tokens page (user menu → Company settings → Company API tokens → Open settings).\ndocs: https://www.kodasoft.pl/docs/pl/api/authentication\n"
source_yaml_url: https://artifacts.apis.io/kodasoft-pl/authentication/kodasoft-pl-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Business Process Management
- Low-Code
- Automation
- Workflows
---
