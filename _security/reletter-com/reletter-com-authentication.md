---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication schemes for Reletter API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Reletter Authentication
name_suffix: Authentication
oauth_flows: []
overview: Reletter declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Reletter
provider_slug: reletter-com
scheme_count: 1
schemes:
- evidence: 'Authenticate with your API key on every request: curl -H "x-reletter-api-key: YOUR_API_KEY" https://api.reletter.com/api/accounts/quota/'
  header: x-reletter-api-key
  how_to_obtain: Get API Access from the Reletter pricing page or your account dashboard
  location: header
  name: Reletter API Key
  type: apiKey
slug: reletter-com-authentication
source_filename: reletter-com-authentication.yml
source_heading: Authentication Profile
source_url: https://reletter.com/developers
source_yaml: "generated: '2026-11-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://reletter.com/developers\nsources:\n- https://reletter.com/developers\n- https://reletter.com/developers/mcp\n- https://help.reletter.com/quick-start\ndescription: Authentication schemes for Reletter API\nschemes:\n- type: apiKey\n  name: Reletter API Key\n  evidence: 'Authenticate with your API key on every request: curl -H \"x-reletter-api-key: YOUR_API_KEY\" https://api.reletter.com/api/accounts/quota/'\n  location: header\n  header: x-reletter-api-key\n  how_to_obtain: Get API Access from the Reletter pricing page or your account dashboard\nnote: No OAuth2, HTTP Bearer, or other authentication methods are documented on the provided pages.\ndocs: https://reletter.com/developers\n"
source_yaml_url: https://artifacts.apis.io/reletter-com/authentication/reletter-com-authentication.yml
summary_line: 1 scheme
tags:
- Newsletters
- Data
- Marketing
- Artificial Intelligence
---
