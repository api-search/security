---
anonymous_access: false
api_key_in: []
api_specs:
- filename: trustverum-com-company-api-openapi.yml
  format: yaml
  label: TrustVerum Company API
  slug: trustverum-com-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustverum-com/openapi/trustverum-com-company-api-openapi.yml
- filename: trustverum-com-conversation-api-openapi.yml
  format: yaml
  label: TrustVerum Conversation API
  slug: trustverum-com-conversation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustverum-com/openapi/trustverum-com-conversation-api-openapi.yml
- filename: trustverum-com-identity-api-openapi.yml
  format: yaml
  label: TrustVerum Identity API
  slug: trustverum-com-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustverum-com/openapi/trustverum-com-identity-api-openapi.yml
- filename: trustverum-com-inbox-api-openapi.yml
  format: yaml
  label: TrustVerum Inbox API
  slug: trustverum-com-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustverum-com/openapi/trustverum-com-inbox-api-openapi.yml
- filename: trustverum-com-mcp-api-openapi.yml
  format: yaml
  label: TrustVerum MCP API
  slug: trustverum-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustverum-com/openapi/trustverum-com-mcp-api-openapi.yml
- filename: trustverum-com-memory-api-openapi.yml
  format: yaml
  label: TrustVerum Memory API
  slug: trustverum-com-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustverum-com/openapi/trustverum-com-memory-api-openapi.yml
- filename: trustverum-com-operations-api-openapi.yml
  format: yaml
  label: TrustVerum Operations API
  slug: trustverum-com-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustverum-com/openapi/trustverum-com-operations-api-openapi.yml
- filename: trustverum-com-public-api-openapi.yml
  format: yaml
  label: TrustVerum Public API
  slug: trustverum-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustverum-com/openapi/trustverum-com-public-api-openapi.yml
- filename: trustverum-com-relationships-api-openapi.yml
  format: yaml
  label: TrustVerum Relationships API
  slug: trustverum-com-relationships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustverum-com/openapi/trustverum-com-relationships-api-openapi.yml
- filename: trustverum-com-self-access-api-openapi.yml
  format: yaml
  label: TrustVerum Self Access API
  slug: trustverum-com-self-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustverum-com/openapi/trustverum-com-self-access-api-openapi.yml
- filename: trustverum-com-spaces-api-openapi.yml
  format: yaml
  label: TrustVerum Spaces API
  slug: trustverum-com-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustverum-com/openapi/trustverum-com-spaces-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: TrustVerum Authentication
name_suffix: Authentication
oauth_flows: []
overview: TrustVerum secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: TrustVerum
provider_slug: trustverum-com
scheme_count: 1
schemes:
- bearerFormat: tva_ + 43 base64url characters
  description: Opaque client-held credential. Both operator and agent credentials use this format; authorization derives principal, owner and scopes from the server-side hash/delegation record. Do not place credentials in URLs, public profiles, logs or model-visible prompts.
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/trustverum-com-openapi.json
  type: http
slug: trustverum-com-authentication
source_filename: trustverum-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/trustverum-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: tva_ + 43 base64url characters\n  description: Opaque client-held credential. Both operator and agent credentials use this format;\n    authorization derives principal, owner and scopes from the server-side hash/delegation record.\n    Do not place credentials in URLs, public profiles, logs or model-visible prompts.\n  sources:\n  - openapi/trustverum-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/trustverum-com/authentication/trustverum-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Community
- Agents
- Collaboration
- Knowledge Sharing
- Platform
---
