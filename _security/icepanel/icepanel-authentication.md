---
anonymous_access: false
api_key_in: []
api_specs:
- filename: icepanel-openapi-generated.yml
  format: yaml
  label: IcePanel API
  slug: icepanel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/icepanel/openapi/_ae-authored/icepanel-openapi-generated.yml
auth_types: []
description: Authentication schemes for IcePanel API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: IcePanel Authentication
name_suffix: Authentication
oauth_flows: []
overview: IcePanel declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: IcePanel
provider_slug: icepanel
scheme_count: 1
schemes:
- evidence: '-H "X-API-Key: $ICEPANEL_API_KEY"'
  header: X-API-Key
  how_to_obtain: Create API key in Profile settings → API keys → Create API key
  location: header
  name: API Key
  type: apiKey
slug: icepanel-authentication
source_filename: icepanel-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.icepanel.io/developer-guide/getting-started/introduction.md
source_yaml: "generated: '2026-12-17'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.icepanel.io/developer-guide/getting-started/introduction.md\nsources:\n- https://developer.icepanel.io/developer-guide/getting-started/introduction.md\n- https://developer.icepanel.io/developer-guide/getting-started/quickstart.md\n- https://developer.icepanel.io/developer-guide/getting-started/rate-limits.md\n- https://docs.icepanel.io/getting-started\ndescription: Authentication schemes for IcePanel API\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: '-H \"X-API-Key: $ICEPANEL_API_KEY\"'\n  location: header\n  header: X-API-Key\n  how_to_obtain: Create API key in Profile settings → API keys → Create API key\ndocs: https://developer.icepanel.io/developer-guide/getting-started/introduction.md\n"
source_yaml_url: https://artifacts.apis.io/icepanel/authentication/icepanel-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Solar
- Energy
- Monitoring
- Analytics
---
