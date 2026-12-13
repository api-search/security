---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pushary-com-account-api-openapi.yml
  format: yaml
  label: Pushary Account API
  slug: pushary-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushary-com/openapi/pushary-com-account-api-openapi.yml
- filename: pushary-com-agents-api-openapi.yml
  format: yaml
  label: Pushary Agents API
  slug: pushary-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushary-com/openapi/pushary-com-agents-api-openapi.yml
- filename: pushary-com-authorization-api-openapi.yml
  format: yaml
  label: Pushary Authorization API
  slug: pushary-com-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushary-com/openapi/pushary-com-authorization-api-openapi.yml
- filename: pushary-com-campaigns-api-openapi.yml
  format: yaml
  label: Pushary Campaigns API
  slug: pushary-com-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushary-com/openapi/pushary-com-campaigns-api-openapi.yml
- filename: pushary-com-decisions-api-openapi.yml
  format: yaml
  label: Pushary Decisions API
  slug: pushary-com-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushary-com/openapi/pushary-com-decisions-api-openapi.yml
- filename: pushary-com-enrollment-api-openapi.yml
  format: yaml
  label: Pushary Enrollment API
  slug: pushary-com-enrollment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushary-com/openapi/pushary-com-enrollment-api-openapi.yml
- filename: pushary-com-flows-api-openapi.yml
  format: yaml
  label: Pushary Flows API
  slug: pushary-com-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushary-com/openapi/pushary-com-flows-api-openapi.yml
- filename: pushary-com-keys-api-openapi.yml
  format: yaml
  label: Pushary Keys API
  slug: pushary-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushary-com/openapi/pushary-com-keys-api-openapi.yml
- filename: pushary-com-notifications-api-openapi.yml
  format: yaml
  label: Pushary Notifications API
  slug: pushary-com-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushary-com/openapi/pushary-com-notifications-api-openapi.yml
- filename: pushary-com-subscribers-api-openapi.yml
  format: yaml
  label: Pushary Subscribers API
  slug: pushary-com-subscribers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushary-com/openapi/pushary-com-subscribers-api-openapi.yml
- filename: pushary-com-templates-api-openapi.yml
  format: yaml
  label: Pushary Templates API
  slug: pushary-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pushary-com/openapi/pushary-com-templates-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Pushary Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pushary secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Pushary
provider_slug: pushary-com
scheme_count: 1
schemes:
- description: 'A Pushary API key, sent as `Authorization: Bearer pk_xxx.xxx`. Create one with `npx -y pushary@latest setup` or in Dashboard > Agent > Settings. The MCP endpoint additionally accepts OAuth 2.0; see /.well-known/oauth-protected-resource.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/pushary-com-openapi.json
  - openapi/pushary-com.json
  type: http
slug: pushary-com-authentication
source_filename: pushary-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/pushary-com-openapi.json, openapi/pushary-com.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'A Pushary API key, sent as `Authorization: Bearer pk_xxx.xxx`. Create one with\n    `npx -y pushary@latest setup` or in Dashboard > Agent > Settings. The MCP endpoint additionally\n    accepts OAuth 2.0; see /.well-known/oauth-protected-resource.'\n  sources:\n  - openapi/pushary-com-openapi.json\n  - openapi/pushary-com.json\n"
source_yaml_url: https://artifacts.apis.io/pushary-com/authentication/pushary-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Automation
- Developer Tools
- Security
- Software-as-a-Service
---
