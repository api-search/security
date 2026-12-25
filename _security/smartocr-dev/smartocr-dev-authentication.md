---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: smartocr-dev-extract-api-openapi.yml
  format: yaml
  label: Smart OCR Extract API
  slug: smartocr-dev-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartocr-dev/openapi/smartocr-dev-extract-api-openapi.yml
- filename: smartocr-dev-extract-async-api-openapi.yml
  format: yaml
  label: Smart OCR Extract Async API
  slug: smartocr-dev-extract-async-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartocr-dev/openapi/smartocr-dev-extract-async-api-openapi.yml
- filename: smartocr-dev-extract-table-api-openapi.yml
  format: yaml
  label: Smart OCR Extract Table API
  slug: smartocr-dev-extract-table-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartocr-dev/openapi/smartocr-dev-extract-table-api-openapi.yml
- filename: smartocr-dev-job-api-openapi.yml
  format: yaml
  label: Smart OCR Job API
  slug: smartocr-dev-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartocr-dev/openapi/smartocr-dev-job-api-openapi.yml
- filename: smartocr-dev-mcp-api-openapi.yml
  format: yaml
  label: Smart OCR MCP API
  slug: smartocr-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartocr-dev/openapi/smartocr-dev-mcp-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Smart OCR Authentication
name_suffix: Authentication
oauth_flows: []
overview: Smart OCR secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Smart OCR
provider_slug: smartocr-dev
scheme_count: 1
schemes:
- description: Developer API key generated at https://app.smartocr.dev (10 free credits on signup).
  docs_text: Authenticate your API requests by including your secret API key in the x-api-key header. You can generate and manage your API keys in the developer dashboard.
  in: header
  key_prefix: ocr-tok_
  name: ApiKeyAuth
  parameter: x-api-key
  sources:
  - openapi/smartocr-dev-openapi.yml
  type: apiKey
slug: smartocr-dev-authentication
source_filename: smartocr-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://smartocr.dev/api-docs\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: Developer API key generated at https://app.smartocr.dev (10 free credits\n    on signup).\n  sources:\n  - openapi/smartocr-dev-openapi.yml\n  key_prefix: ocr-tok_\n  docs_text: Authenticate your API requests by including your secret API key in the\n    x-api-key header. You can generate and manage your API keys in the developer dashboard.\ndocs: https://smartocr.dev/api-docs\nanonymous_access: The remote MCP server (https://api.smartocr.dev/mcp) can be used\n  without x-api-key on an anonymous free tier of 2 free documents/day; an api_key\n  tool argument is also accepted.\nkey_management: Keys are created in the dashboard at https://app.smartocr.dev; the\n  homepage claims \"Scoped API keys\" without documenting scopes.\n"
source_yaml_url: https://artifacts.apis.io/smartocr-dev/authentication/smartocr-dev-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- OCR
- Document Extraction
- Invoices
- Receipts
- PDF
- JSON
- MCP
- Artificial Intelligence
---
