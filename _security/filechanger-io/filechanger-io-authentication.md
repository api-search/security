---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: filechanger-io-convert-api-openapi.yml
  format: yaml
  label: FileChanger Convert API
  slug: filechanger-io-convert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filechanger-io/openapi/filechanger-io-convert-api-openapi.yml
- filename: filechanger-io-formats-api-openapi.yml
  format: yaml
  label: FileChanger Formats API
  slug: filechanger-io-formats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filechanger-io/openapi/filechanger-io-formats-api-openapi.yml
- filename: filechanger-io-jobs-api-openapi.yml
  format: yaml
  label: FileChanger Jobs API
  slug: filechanger-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filechanger-io/openapi/filechanger-io-jobs-api-openapi.yml
- filename: filechanger-io-workflows-api-openapi.yml
  format: yaml
  label: FileChanger Workflows API
  slug: filechanger-io-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filechanger-io/openapi/filechanger-io-workflows-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: FileChanger Authentication
name_suffix: Authentication
oauth_flows: []
overview: FileChanger secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: FileChanger
provider_slug: filechanger-io
scheme_count: 1
schemes:
- description: All API requests require an API key passed in the X-Api-Key header. Create your key from the dashboard.
  in: header
  key_prefix: fc_
  key_scopes:
    evidence: Your API key (with execute, read, review, or admin scope)
    note: 'Scopes are API-key scopes, not OAuth scopes: execute for convert and convert_file, read for get_conversion (admin covers both).'
    values:
    - execute
    - read
    - review
    - admin
  name: ApiKeyAuth
  notes:
  - API keys are prefixed with fc_ and must be kept secret.
  - Keys are hashed before storage, so a key is shown once at creation and never again.
  - An account can hold up to 10 active keys at once, each with a name of your choosing.
  parameter: X-Api-Key
  sources:
  - openapi/filechanger-io-openapi.yml
  - https://filechanger.io/docs#authentication
  type: apiKey
  unauthenticated_operations:
  - GET /api/formats
  - MCP initialize, tools/list, list_formats, docs
slug: filechanger-io-authentication
source_filename: filechanger-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://filechanger.io/docs#authentication\n- https://filechanger.io/llms.txt\ndocs: https://filechanger.io/docs#authentication\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  key_prefix: fc_\n  description: All API requests require an API key passed in the X-Api-Key header. Create your key from the dashboard.\n  notes:\n  - API keys are prefixed with fc_ and must be kept secret.\n  - Keys are hashed before storage, so a key is shown once at creation and never again.\n  - An account can hold up to 10 active keys at once, each with a name of your choosing.\n  key_scopes:\n    values:\n    - execute\n    - read\n    - review\n    - admin\n    evidence: Your API key (with execute, read, review, or admin scope)\n    note: 'Scopes are API-key scopes, not OAuth scopes: execute for convert and convert_file, read for get_conversion\
  \ (admin covers both).'\n  unauthenticated_operations:\n  - GET /api/formats\n  - MCP initialize, tools/list, list_formats, docs\n  sources:\n  - openapi/filechanger-io-openapi.yml\n  - https://filechanger.io/docs#authentication\nerrors:\n- status: 401\n  error: Missing API key\n- status: 401\n  error: Invalid API key\n- status: 403\n  error: API key disabled\n- status: 403\n  error: Insufficient scope\n"
source_yaml_url: https://artifacts.apis.io/filechanger-io/authentication/filechanger-io-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- File Conversion
- Documents
- Media Conversion
- MCP
- Workflows
- Developer Tools
---
