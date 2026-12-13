---
anonymous_access: false
api_key_in: []
api_specs:
- filename: jsonpage-com-api-openapi.json
  format: json
  label: Jsonpage API API
  slug: jsonpage-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jsonpage-com/openapi/_original/jsonpage-com-api-openapi.json
auth_types: []
description: Authentication methods as published on the page.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Jsonpage Authentication
name_suffix: Authentication
oauth_flows: []
overview: Jsonpage declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Jsonpage
provider_slug: jsonpage-com
scheme_count: 1
schemes:
- evidence: "curl \"https://api.jsonpage.com/v2/companies/FR-652014051?include=address,vat,signals,sanctions\" \\\n -H \"X-API-Key: $JSONPAGE_API_KEY\""
  header: X-API-Key
  location: header
  name: X-API-Key
  type: apiKey
slug: jsonpage-com-authentication
source_filename: jsonpage-com-authentication.yml
source_heading: Authentication Profile
source_url: https://jsonpage.com/en/resources/is-this-company-real-checks-before-signing
source_yaml: "generated: '2026-12-02'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://jsonpage.com/en/resources/is-this-company-real-checks-before-signing\nsources:\n- https://jsonpage.com/en/resources/is-this-company-real-checks-before-signing\ndescription: Authentication methods as published on the page.\nschemes:\n- type: apiKey\n  name: X-API-Key\n  evidence: \"curl \\\"https://api.jsonpage.com/v2/companies/FR-652014051?include=address,vat,signals,sanctions\\\" \\\\\\n -H \\\"X-API-Key: $JSONPAGE_API_KEY\\\"\"\n  location: header\n  header: X-API-Key\ndocs: https://jsonpage.com/en/resources/is-this-company-real-checks-before-signing\n"
source_yaml_url: https://artifacts.apis.io/jsonpage-com/authentication/jsonpage-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Finance
- Data
- Verification
---
