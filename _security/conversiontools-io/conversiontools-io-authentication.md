---
anonymous_access: false
api_key_in: []
api_specs:
- filename: conversiontools-io-configuration-api-openapi.yml
  format: yaml
  label: Conversion Tools Configuration API
  slug: conversiontools-io-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conversiontools-io/openapi/conversiontools-io-configuration-api-openapi.yml
- filename: conversiontools-io-files-api-openapi.yml
  format: yaml
  label: Conversion Tools Files API
  slug: conversiontools-io-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conversiontools-io/openapi/conversiontools-io-files-api-openapi.yml
- filename: conversiontools-io-tasks-api-openapi.yml
  format: yaml
  label: Conversion Tools Tasks API
  slug: conversiontools-io-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conversiontools-io/openapi/conversiontools-io-tasks-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Conversion Tools Authentication
name_suffix: Authentication
oauth_flows: []
overview: Conversion Tools secures its APIs with http and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Conversion Tools
provider_slug: conversiontools-io
scheme_count: 3
schemes:
- description: 'API token obtained from your Profile page at https://conversiontools.io/profile


    Include in the Authorization header: `Authorization: Bearer YOUR_API_TOKEN`'
  name: bearerAuth
  notes: 'The token is generated when the account is created and shown on the profile page; regenerating it invalidates the previous token immediately. Verify with GET https://api.conversiontools.io/v1/ which returns {"error": null}; a bad token returns 401 {"error": "Not authorized"}.'
  scheme: bearer
  sources:
  - openapi/conversiontools-io-openapi.yml
  type: http
- applies_to: https://mcp.conversiontools.io/mcp
  description: The hosted MCP server authenticates via OAuth (browser login) by default, with an API token Bearer header as the alternative for CI. Authorization server https://conversiontools.io/api (RFC 9728 protected-resource metadata).
  name: mcpOAuth
  scopes:
  - convert
  - convert:read
  - convert:write
  - profile
  sources:
  - https://conversiontools.io/docs/mcp
  - https://mcp.conversiontools.io/.well-known/oauth-protected-resource
  type: oauth2
- applies_to: https://api-parse.conversiontools.io
  description: Parse (https://api-parse.conversiontools.io) uses its own API key, created on the Parse API keys page, sent as an Authorization header.
  name: parseApiKey
  scheme: bearer
  sources:
  - https://parse.conversiontools.io/docs/authentication
  type: http
slug: conversiontools-io-authentication
source_filename: conversiontools-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- openapi/conversiontools-io-openapi.yml\n- https://conversiontools.io/llms-full.txt\n- https://parse.conversiontools.io/llms-full.txt\n- https://mcp.conversiontools.io/.well-known/oauth-protected-resource\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'API token obtained from your Profile page at https://conversiontools.io/profile\n\n\n    Include in the Authorization header: `Authorization: Bearer YOUR_API_TOKEN`'\n  sources:\n  - openapi/conversiontools-io-openapi.yml\n  notes: 'The token is generated when the account is created and shown on the profile page; regenerating it invalidates\n    the previous token immediately. Verify with GET https://api.conversiontools.io/v1/ which returns {\"error\": null};\n    a bad token returns 401 {\"error\": \"Not authorized\"}.'\n- name: mcpOAuth\n  type: oauth2\n  description: The hosted MCP server authenticates\
  \ via OAuth (browser login) by default, with an API token Bearer\n    header as the alternative for CI. Authorization server https://conversiontools.io/api (RFC 9728 protected-resource\n    metadata).\n  scopes:\n  - convert\n  - convert:read\n  - convert:write\n  - profile\n  applies_to: https://mcp.conversiontools.io/mcp\n  sources:\n  - https://conversiontools.io/docs/mcp\n  - https://mcp.conversiontools.io/.well-known/oauth-protected-resource\n- name: parseApiKey\n  type: http\n  scheme: bearer\n  description: Parse (https://api-parse.conversiontools.io) uses its own API key, created on the Parse API keys\n    page, sent as an Authorization header.\n  applies_to: https://api-parse.conversiontools.io\n  sources:\n  - https://parse.conversiontools.io/docs/authentication\ndocs: https://conversiontools.io/llms-full.txt\n"
source_yaml_url: https://artifacts.apis.io/conversiontools-io/authentication/conversiontools-io-authentication.yml
summary_line: http/oauth2 · 3 schemes
tags:
- Company
- File Conversion
- Document Processing
- Data Extraction
- OCR
- PDF
- MCP
- Developer Tools
---
