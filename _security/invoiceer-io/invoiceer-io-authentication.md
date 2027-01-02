---
anonymous_access: true
api_key_in: []
api_specs:
- filename: invoiceer-io-einvoice-api-openapi.yml
  format: yaml
  label: Invoiceer Einvoice API
  slug: invoiceer-io-einvoice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invoiceer-io/openapi/invoiceer-io-einvoice-api-openapi.yml
- filename: invoiceer-io-leitweg-api-openapi.yml
  format: yaml
  label: Invoiceer Leitweg API
  slug: invoiceer-io-leitweg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invoiceer-io/openapi/invoiceer-io-leitweg-api-openapi.yml
- filename: invoiceer-io-validate-api-openapi.yml
  format: yaml
  label: Invoiceer Validate API
  slug: invoiceer-io-validate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invoiceer-io/openapi/invoiceer-io-validate-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: Invoiceer Authentication
name_suffix: Authentication
oauth_flows: []
overview: Invoiceer declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Invoiceer
provider_slug: invoiceer-io
scheme_count: 1
schemes:
- applies_to:
  - REST API https://invoiceer.io/api/*
  - MCP https://invoiceer.io/mcp
  description: 'Free API, no key: "One POST, a JSON answer, no API key." The MCP server needs no sign-up and no API key.'
  type: none
slug: invoiceer-io-authentication
source_filename: invoiceer-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://invoiceer.io/api\ndocs: https://invoiceer.io/api\nschemes:\n- type: none\n  description: 'Free API, no key: \"One POST, a JSON answer, no API key.\" The MCP server needs no sign-up and no API key.'\n  applies_to: [REST API https://invoiceer.io/api/*, MCP https://invoiceer.io/mcp]\nnote: The OpenAPI declares no securitySchemes, consistent with the docs. Access is throttled by a per-IP fair-use limit instead of credentials.\n"
source_yaml_url: https://artifacts.apis.io/invoiceer-io/authentication/invoiceer-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- E-Invoicing
- XRechnung
- ZUGFeRD
- Peppol
- EN 16931
- Validation
- Invoicing
- MCP
---
