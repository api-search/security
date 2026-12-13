---
anonymous_access: false
api_key_in: []
api_specs:
- filename: supermailos-com-agent-inboxes-api-openapi.yml
  format: yaml
  label: SuperMailOS Agent inboxes API
  slug: supermailos-com-agent-inboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supermailos-com/openapi/supermailos-com-agent-inboxes-api-openapi.yml
- filename: supermailos-com-approvals-api-openapi.yml
  format: yaml
  label: SuperMailOS Approvals API
  slug: supermailos-com-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supermailos-com/openapi/supermailos-com-approvals-api-openapi.yml
- filename: supermailos-com-attachments-api-openapi.yml
  format: yaml
  label: SuperMailOS Attachments API
  slug: supermailos-com-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supermailos-com/openapi/supermailos-com-attachments-api-openapi.yml
- filename: supermailos-com-domains-api-openapi.yml
  format: yaml
  label: SuperMailOS Domains API
  slug: supermailos-com-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supermailos-com/openapi/supermailos-com-domains-api-openapi.yml
- filename: supermailos-com-mailboxes-api-openapi.yml
  format: yaml
  label: SuperMailOS Mailboxes API
  slug: supermailos-com-mailboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supermailos-com/openapi/supermailos-com-mailboxes-api-openapi.yml
- filename: supermailos-com-messages-api-openapi.yml
  format: yaml
  label: SuperMailOS Messages API
  slug: supermailos-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supermailos-com/openapi/supermailos-com-messages-api-openapi.yml
- filename: supermailos-com-sending-api-openapi.yml
  format: yaml
  label: SuperMailOS Sending API
  slug: supermailos-com-sending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supermailos-com/openapi/supermailos-com-sending-api-openapi.yml
- filename: supermailos-com-threads-api-openapi.yml
  format: yaml
  label: SuperMailOS Threads API
  slug: supermailos-com-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supermailos-com/openapi/supermailos-com-threads-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: SuperMailOS Authentication
name_suffix: Authentication
oauth_flows: []
overview: SuperMailOS secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: SuperMailOS
provider_slug: supermailos-com
scheme_count: 1
schemes:
- bearerFormat: smk_…
  description: A workspace API key from Settings → Developers → API keys.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/supermailos-com-openapi.json
  type: http
slug: supermailos-com-authentication
source_filename: supermailos-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: derived\nsource: openapi/supermailos-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: smk_…\n  description: A workspace API key from Settings → Developers → API keys.\n  sources:\n  - openapi/supermailos-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/supermailos-com/authentication/supermailos-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Email
- Software-as-a-Service
- Business
- Domains
- Productivity
---
