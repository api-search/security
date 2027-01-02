---
anonymous_access: false
api_key_in: []
api_specs:
- filename: dropify-cloud-changes-api-openapi.yml
  format: yaml
  label: Dropify Changes API
  slug: dropify-cloud-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropify-cloud/openapi/dropify-cloud-changes-api-openapi.yml
- filename: dropify-cloud-dropify-api-api-openapi.yml
  format: yaml
  label: Dropify Dropify API
  slug: dropify-cloud-dropify-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropify-cloud/openapi/dropify-cloud-dropify-api-api-openapi.yml
- filename: dropify-cloud-mcp-api-openapi.yml
  format: yaml
  label: Dropify MCP API
  slug: dropify-cloud-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropify-cloud/openapi/dropify-cloud-mcp-api-openapi.yml
- filename: dropify-cloud-me-api-openapi.yml
  format: yaml
  label: Dropify Me API
  slug: dropify-cloud-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropify-cloud/openapi/dropify-cloud-me-api-openapi.yml
- filename: dropify-cloud-openapi-json-api-openapi.yml
  format: yaml
  label: Dropify Openapi.json API
  slug: dropify-cloud-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropify-cloud/openapi/dropify-cloud-openapi-json-api-openapi.yml
- filename: dropify-cloud-products-api-openapi.yml
  format: yaml
  label: Dropify Products API
  slug: dropify-cloud-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropify-cloud/openapi/dropify-cloud-products-api-openapi.yml
- filename: dropify-cloud-search-api-openapi.yml
  format: yaml
  label: Dropify Search API
  slug: dropify-cloud-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropify-cloud/openapi/dropify-cloud-search-api-openapi.yml
- filename: dropify-cloud-stores-api-openapi.yml
  format: yaml
  label: Dropify Stores API
  slug: dropify-cloud-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropify-cloud/openapi/dropify-cloud-stores-api-openapi.yml
- filename: dropify-cloud-artists-api-openapi.yml
  format: yaml
  label: Dropify Artists API
  slug: dropify-cloud-artists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropify-cloud/openapi/dropify-cloud-artists-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Dropify Authentication
name_suffix: Authentication
oauth_flows: []
overview: Dropify secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Dropify
provider_slug: dropify-cloud
scheme_count: 1
schemes:
- description: 'Authorization: Bearer <token>'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/dropify-cloud-openapi.yml
  - https://dropify.cloud/developers
  type: http
slug: dropify-cloud-authentication
source_filename: dropify-cloud-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://dropify.cloud/developers\ndocs: https://dropify.cloud/developers\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'Authorization: Bearer <token>'\n  sources:\n  - openapi/dropify-cloud-openapi.yml\n  - https://dropify.cloud/developers\ntoken_issuance:\n  where: https://app.dropify.cloud/developers\n  docs_text: \"Create a token in the app, then pick your client.\"\n  plan_required: All Access\n  revocable: true\n  revocation_text: \"It's read-only, and you can revoke a token any time.\"\n  scope_text: \"A token reads every artist and store.\"\nmcp_auth:\n  header: \"Authorization: Bearer YOUR_TOKEN (Claude Code, Cursor)\"\n  url_embedded_token: https://production.dropify.cloud/api/v1/mcp/YOUR_TOKEN\n  note: For Claude and ChatGPT custom connectors the docs say to paste the private URL ending in the token and pick \"No sign-in\" / \"No authentication\". The spec\
  \ models this as postMcpWithToken (POST /mcp/{token}).\noauth: none documented\n"
source_yaml_url: https://artifacts.apis.io/dropify-cloud/authentication/dropify-cloud-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Merchandise
- E-Commerce
- Inventory
- Restock Alerts
- Product Data
- MCP
- Discord
---
