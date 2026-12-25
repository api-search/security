---
anonymous_access: false
api_key_in: []
api_specs:
- filename: usestable-com-companies-api-openapi.yml
  format: yaml
  label: Stable Companies API
  slug: usestable-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usestable-com/openapi/usestable-com-companies-api-openapi.yml
- filename: usestable-com-filings-api-openapi.yml
  format: yaml
  label: Stable Filings API
  slug: usestable-com-filings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usestable-com/openapi/usestable-com-filings-api-openapi.yml
- filename: usestable-com-locations-api-openapi.yml
  format: yaml
  label: Stable Locations API
  slug: usestable-com-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usestable-com/openapi/usestable-com-locations-api-openapi.yml
- filename: usestable-com-mail-items-api-openapi.yml
  format: yaml
  label: Stable Mail Items API
  slug: usestable-com-mail-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usestable-com/openapi/usestable-com-mail-items-api-openapi.yml
- filename: usestable-com-shipments-api-openapi.yml
  format: yaml
  label: Stable Shipments API
  slug: usestable-com-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usestable-com/openapi/usestable-com-shipments-api-openapi.yml
- filename: usestable-com-tags-api-openapi.yml
  format: yaml
  label: Stable Tags API
  slug: usestable-com-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usestable-com/openapi/usestable-com-tags-api-openapi.yml
- filename: usestable-com-teams-api-openapi.yml
  format: yaml
  label: Stable Teams API
  slug: usestable-com-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usestable-com/openapi/usestable-com-teams-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Stable Authentication
name_suffix: Authentication
oauth_flows: []
overview: Stable declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Stable
provider_slug: usestable-com
scheme_count: 1
schemes:
- authorization: The user role of the API key governs allowed actions (HTTP 403 when not allowed).
  description: The Stable API authenticates using API keys passed in the `x-api-key` header.
  expiry: Keys do not expire.
  failure_status: 400
  failure_text: If you fail to supply a valid API key, you'll receive an HTTP 400 error in response.
  id: x-api-key
  in: header
  key_prefixes:
    sandbox: stbl_dev_
  name: x-api-key
  obtain: Stable Dashboard > Settings > API Keys (https://dashboard.usestable.com/settings/api-keys). The API key is only shown once.
  rotation: Create a new key, deploy it, then revoke the old key.
  type: apiKey
slug: usestable-com-authentication
source_filename: usestable-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.usestable.com/reference/authentication\ndocs: https://docs.usestable.com/reference/authentication\nname: Stable authentication\nschemes:\n- id: x-api-key\n  type: apiKey\n  in: header\n  name: x-api-key\n  description: The Stable API authenticates using API keys passed in the `x-api-key` header.\n  obtain: Stable Dashboard > Settings > API Keys (https://dashboard.usestable.com/settings/api-keys). The API key is only shown once.\n  key_prefixes:\n    sandbox: stbl_dev_\n  expiry: Keys do not expire.\n  rotation: Create a new key, deploy it, then revoke the old key.\n  failure_status: 400\n  failure_text: If you fail to supply a valid API key, you'll receive an HTTP 400 error in response.\n  authorization: The user role of the API key governs allowed actions (HTTP 403 when not allowed).\nmcp:\n  description: The Stable MCP server is authenticated with an API key sent in an `x-api-key` header.\n  docs: https://docs.usestable.com/reference/ai-and-mcp\n\
  webhooks:\n  signing: Svix format, signed with svix-id, svix-timestamp and svix-signature headers.\n  docs: https://docs.usestable.com/reference/webhooks\noauth2: false\n"
source_yaml_url: https://artifacts.apis.io/usestable-com/authentication/usestable-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Virtual Mailbox
- Business Address
- Registered Agent
- Compliance
- Mail Scanning
- Embedded Platforms
---
