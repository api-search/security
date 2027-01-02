---
anonymous_access: true
api_key_in: []
api_specs:
- filename: dehor-dev-openapi-generated.yml
  format: yaml
  label: MCP Fiscal Brasil REST API
  slug: mcp-fiscal-brasil-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dehor-dev/openapi/_ae-authored/dehor-dev-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: MCP Fiscal Brasil Authentication
name_suffix: Authentication
oauth_flows: []
overview: MCP Fiscal Brasil declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: MCP Fiscal Brasil
provider_slug: dehor-dev
scheme_count: 1
schemes:
- description: 'Docs (Autenticacao): "A v0.2.x não implementa autenticação na API." Operators are told to put the self-hosted API behind a proxy or API gateway with OAuth2/OIDC, an API key or mTLS before exposing it. The MCP server and public-data lookups need no sign-up or API key.'
  name: no authentication
  type: none
slug: dehor-dev-authentication
source_filename: dehor-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://dehor-labs.github.io/mcp-fiscal-brasil/interfaces/rest-api/\ndocs: https://dehor-labs.github.io/mcp-fiscal-brasil/interfaces/rest-api/\nname: MCP Fiscal Brasil authentication\nschemes:\n- type: none\n  name: no authentication\n  description: 'Docs (Autenticacao): \"A v0.2.x não implementa autenticação na API.\" Operators are told to put the self-hosted API behind a proxy or API gateway with OAuth2/OIDC, an API key or mTLS before exposing it. The MCP server and public-data lookups need no sign-up or API key.'\nupstream_credentials:\n- name: A1 digital certificate\n  env_vars: [NFE_CERTIFICADO_PATH, NFE_CERTIFICADO_SENHA]\n  applies_to: consultar_status_sefaz (required since 0.6.0) and other SEFAZ/mTLS integrations\n  evidence: https://github.com/DeHor-Labs/mcp-fiscal-brasil/blob/main/CHANGELOG.md\n"
source_yaml_url: https://artifacts.apis.io/dehor-dev/authentication/dehor-dev-authentication.yml
summary_line: 1 scheme
tags:
- Company
- MCP
- Brazil
- Tax
- Accounting
- Invoicing
- Open Source
- Government Data
---
