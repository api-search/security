---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sleuthxbt-com-openapi-generated.yml
  format: yaml
  label: SleuthXBT API
  slug: sleuthxbt-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sleuthxbt-com/openapi/_ae-authored/sleuthxbt-com-openapi-generated.yml
auth_types: []
description: Authentication methods for SleuthXBT API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: SleuthXBT Authentication
name_suffix: Authentication
oauth_flows: []
overview: SleuthXBT declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: SleuthXBT
provider_slug: sleuthxbt-com
scheme_count: 2
schemes:
- evidence: 'Authenticate every request with `Authorization: Bearer <key>`'
  header: Authorization
  how_to_obtain: Create an API key at https://sleuthxbt.com/dashboard/api-keys
  location: header
  name: Bearer token
  type: http-bearer
- evidence: '`x-api-key: <key>`'
  header: x-api-key
  how_to_obtain: Create an API key at https://sleuthxbt.com/dashboard/api-keys
  location: header
  name: x-api-key header
  type: apiKey
slug: sleuthxbt-com-authentication
source_filename: sleuthxbt-com-authentication.yml
source_heading: Authentication Profile
source_url: https://sleuthxbt.com/tools/token-holder-analysis
source_yaml: "generated: '2026-12-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://sleuthxbt.com/tools/token-holder-analysis\nsources:\n- https://sleuthxbt.com/tools/token-holder-analysis\n- https://sleuthxbt.com/tools/crypto-due-diligence\n- https://sleuthxbt.com/compare/token-sniffer-alternative\n- https://sleuthxbt.com/docs/quickstart.md\ndescription: Authentication methods for SleuthXBT API\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: 'Authenticate every request with `Authorization: Bearer <key>`'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key at https://sleuthxbt.com/dashboard/api-keys\n- type: apiKey\n  name: x-api-key header\n  evidence: '`x-api-key: <key>`'\n  location: header\n  header: x-api-key\n  how_to_obtain: Create an API key at https://sleuthxbt.com/dashboard/api-keys\nnote: The documentation states there is no OAuth support.\ndocs: https://sleuthxbt.com/tools/token-holder-analysis\n"
source_yaml_url: https://artifacts.apis.io/sleuthxbt-com/authentication/sleuthxbt-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- On-Chain Analytics
- AI Agents
- Blockchain
- Data API
---
