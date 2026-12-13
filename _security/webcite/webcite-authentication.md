---
anonymous_access: false
api_key_in: []
api_specs:
- filename: webcite-check-quotes-api-openapi.yml
  format: yaml
  label: Webcite Check quotes API
  slug: webcite-check-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webcite/openapi/webcite-check-quotes-api-openapi.yml
- filename: webcite-figures-and-conflicts-api-openapi.yml
  format: yaml
  label: Webcite Figures and conflicts API
  slug: webcite-figures-and-conflicts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webcite/openapi/webcite-figures-and-conflicts-api-openapi.yml
- filename: webcite-parse-documents-api-openapi.yml
  format: yaml
  label: Webcite Parse documents API
  slug: webcite-parse-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webcite/openapi/webcite-parse-documents-api-openapi.yml
- filename: webcite-retained-sources-api-openapi.yml
  format: yaml
  label: Webcite Retained sources API
  slug: webcite-retained-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webcite/openapi/webcite-retained-sources-api-openapi.yml
- filename: webcite-saved-citations-api-openapi.yml
  format: yaml
  label: Webcite Saved citations API
  slug: webcite-saved-citations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webcite/openapi/webcite-saved-citations-api-openapi.yml
- filename: webcite-search-sources-api-openapi.yml
  format: yaml
  label: Webcite Search sources API
  slug: webcite-search-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webcite/openapi/webcite-search-sources-api-openapi.yml
- filename: webcite-upload-api-openapi.yml
  format: yaml
  label: Webcite Upload API
  slug: webcite-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webcite/openapi/webcite-upload-api-openapi.yml
- filename: webcite-verify-claims-api-openapi.yml
  format: yaml
  label: Webcite Verify claims API
  slug: webcite-verify-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webcite/openapi/webcite-verify-claims-api-openapi.yml
auth_types: []
description: Authentication methods for Webcite APIs
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Webcite Authentication
name_suffix: Authentication
oauth_flows: []
overview: Webcite declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Webcite
provider_slug: webcite
scheme_count: 2
schemes:
- evidence: Send your Webcite API key in the x-api-key header, keep development and production keys apart, and sign in to the hosted MCP server with OAuth or a key.
  header: x-api-key
  how_to_obtain: Create and manage keys in the API Keys page.
  location: header
  name: Webcite API Key
  type: apiKey
- evidence: 'API key, for a client without OAuth: send an Authorization: Bearer YOUR_API_KEY or x-api-key: YOUR_API_KEY request header.'
  header: Authorization
  how_to_obtain: Create and manage keys in the API Keys page.
  location: header
  name: Webcite API Key Bearer
  type: http-bearer
slug: webcite-authentication
source_filename: webcite-authentication.yml
source_heading: Authentication Profile
source_url: https://webcite.co/api-docs/authentication.md
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://webcite.co/api-docs/authentication.md\nsources:\n- https://webcite.co/api-docs/authentication.md\n- https://webcite.co/api-docs/authentication\n- https://webcite.co/blog/mcp-security-vulnerabilities-authentication/\n- https://webcite.co/blog/c2pa-content-credentials-developer-guide/\ndescription: Authentication methods for Webcite APIs\nschemes:\n- type: apiKey\n  name: Webcite API Key\n  evidence: Send your Webcite API key in the x-api-key header, keep development and production keys apart, and sign in to the hosted MCP server\n    with OAuth or a key.\n  location: header\n  header: x-api-key\n  how_to_obtain: Create and manage keys in the API Keys page.\n- type: http-bearer\n  name: Webcite API Key Bearer\n  evidence: 'API key, for a client without OAuth: send an Authorization: Bearer YOUR_API_KEY or x-api-key: YOUR_API_KEY request header.'\n  location: header\n  header:\
  \ Authorization\n  how_to_obtain: Create and manage keys in the API Keys page.\nnote: OAuth sign‑in is mentioned for MCP connectors but no token or authorize URLs are provided on the pages.\ndocs: https://webcite.co/api-docs/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/webcite/authentication/webcite-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Fact Checking
- Document Parsing
- Evidence
---
