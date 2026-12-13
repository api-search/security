---
anonymous_access: false
api_key_in: []
api_specs:
- filename: zeeg-me-api-openapi.yml
  format: yaml
  label: Zeeg Public API API
  slug: zeeg-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeeg-me/openapi/_original/zeeg-me-api-openapi.yml
auth_types: []
description: Authentication schemes for Zeeg API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Zeeg Authentication
name_suffix: Authentication
oauth_flows: []
overview: Zeeg declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Zeeg
provider_slug: zeeg-me
scheme_count: 1
schemes:
- evidence: All Zeeg API endpoints require authentication via a Bearer token sent in the `Authorization` header.
  header: Authorization
  how_to_obtain: 'Generate an API token from the Zeeg dashboard: **[Account Settings > API](https://app.zeeg.me/account/settings/api-access)**'
  location: header
  name: Bearer
  type: http-bearer
slug: zeeg-me-authentication
source_filename: zeeg-me-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.zeeg.me/authentication.md
source_yaml: "generated: '2026-11-29'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.zeeg.me/authentication.md\nsources:\n- https://developer.zeeg.me/authentication.md\n- https://developer.zeeg.me/quickstart.md\ndescription: Authentication schemes for Zeeg API\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: All Zeeg API endpoints require authentication via a Bearer token sent in the `Authorization` header.\n  location: header\n  header: Authorization\n  how_to_obtain: 'Generate an API token from the Zeeg dashboard: **[Account Settings > API](https://app.zeeg.me/account/settings/api-access)**'\ndocs: https://developer.zeeg.me/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/zeeg-me/authentication/zeeg-me-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Phone
- Scheduling
- Automation
- CRM
---
