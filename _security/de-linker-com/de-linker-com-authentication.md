---
anonymous_access: true
api_key_in: []
api_specs:
- filename: de-linker-com-grid-compliance-api-openapi.yml
  format: yaml
  label: EU Grid Compliance API
  slug: grid-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/de-linker-com/openapi/de-linker-com-grid-compliance-api-openapi.yml
- filename: de-linker-com-commercial-catalog-api-openapi.yml
  format: yaml
  label: EU C&I BESS Equipment Specifications API
  slug: commercial-equipment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/de-linker-com/openapi/de-linker-com-commercial-catalog-api-openapi.yml
- filename: de-linker-com-compatibility-api-openapi.yml
  format: yaml
  label: Inverter-Battery Compatibility API
  slug: compatibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/de-linker-com/openapi/de-linker-com-compatibility-api-openapi.yml
- filename: de-linker-com-customs-adr-api-openapi.yml
  format: yaml
  label: EU Customs & ADR Classification API
  slug: customs-adr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/de-linker-com/openapi/de-linker-com-customs-adr-api-openapi.yml
auth_types:
- none
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: Linker Technology Authentication
name_suffix: Authentication
oauth_flows: []
overview: Linker Technology secures its APIs with none across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Linker Technology
provider_slug: de-linker-com
scheme_count: 1
schemes:
- description: 'No key, account or sign-up. The docs state "Auth: None", the OpenAPI declares security [], and anonymous GET, MCP initialize and tools/list calls all answered 200 on 2026-12-24.'
  name: anonymous
  surface: REST and MCP at https://eu-bess-grid-mcp.srchesterjohn.workers.dev, and the Engineering Feed
  type: none
slug: de-linker-com-authentication
source_filename: de-linker-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://eu-bess-grid-mcp.srchesterjohn.workers.dev/docs\n- https://eu-bess-grid-mcp.srchesterjohn.workers.dev/openapi.json\n- https://de-linker.com/wp-json/linker/v1/engineering-feed\ndocs: https://eu-bess-grid-mcp.srchesterjohn.workers.dev/docs\nsummary:\n  types:\n  - none\nschemes:\n- name: anonymous\n  type: none\n  surface: REST and MCP at https://eu-bess-grid-mcp.srchesterjohn.workers.dev, and the Engineering Feed\n  description: 'No key, account or sign-up. The docs state \"Auth: None\", the OpenAPI declares security [], and anonymous GET, MCP initialize and\n    tools/list calls all answered 200 on 2026-12-24.'\n"
source_yaml_url: https://artifacts.apis.io/de-linker-com/authentication/de-linker-com-authentication.yml
summary_line: none · 1 scheme
tags:
- Energy
- Solar
- Storage
- Inverters
- Batteries
- Battery Energy Storage
- Grid Compliance
- Regulatory
- MCP
---
