---
anonymous_access: false
api_key_in: []
api_specs:
- filename: orgcount-com-v1-openapi.json
  format: json
  label: OrgCount API V1 API
  slug: orgcount-api-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orgcount-com/openapi/_original/orgcount-com-v1-openapi.json
auth_types: []
description: Authentication schemes for OrgCount
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: OrgCount Authentication
name_suffix: Authentication
oauth_flows: []
overview: OrgCount declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: OrgCount
provider_slug: orgcount-com
scheme_count: 1
schemes:
- evidence: 'Send the key in one of two headers:


    ```sh

    curl "https://orgcount.com/api/v1/watchlists" -H "Authorization: Bearer $ORGCOUNT_API_KEY"

    ```'
  header: Authorization
  location: header
  name: API Key (Authorization Bearer)
  type: apiKey
slug: orgcount-com-authentication
source_filename: orgcount-com-authentication.yml
source_heading: Authentication Profile
source_url: https://orgcount.com/docs/authentication.md
source_yaml: "generated: '2026-12-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://orgcount.com/docs/authentication.md\nsources:\n- https://orgcount.com/docs/authentication.md\n- https://orgcount.com/docs/authentication\n- https://orgcount.com/docs/getting-started.md\n- https://orgcount.com/docs/getting-started\ndescription: Authentication schemes for OrgCount\nschemes:\n- type: apiKey\n  name: API Key (Authorization Bearer)\n  evidence: 'Send the key in one of two headers:\n\n\n    ```sh\n\n    curl \"https://orgcount.com/api/v1/watchlists\" -H \"Authorization: Bearer $ORGCOUNT_API_KEY\"\n\n    ```'\n  location: header\n  header: Authorization\ndocs: https://orgcount.com/docs/authentication.md\nnote: 2 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/orgcount-com/authentication/orgcount-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Workforce
- Analytics
- Human Resources
---
