---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tryorcha-com-directory-sync-api-openapi.yml
  format: yaml
  label: Orcha Directory sync API
  slug: tryorcha-com-directory-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryorcha-com/openapi/tryorcha-com-directory-sync-api-openapi.yml
- filename: tryorcha-com-feedback-api-openapi.yml
  format: yaml
  label: Orcha Feedback API
  slug: tryorcha-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryorcha-com/openapi/tryorcha-com-feedback-api-openapi.yml
- filename: tryorcha-com-files-api-openapi.yml
  format: yaml
  label: Orcha Files API
  slug: tryorcha-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryorcha-com/openapi/tryorcha-com-files-api-openapi.yml
- filename: tryorcha-com-filesystem-api-openapi.yml
  format: yaml
  label: Orcha Filesystem API
  slug: tryorcha-com-filesystem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryorcha-com/openapi/tryorcha-com-filesystem-api-openapi.yml
- filename: tryorcha-com-folders-api-openapi.yml
  format: yaml
  label: Orcha Folders API
  slug: tryorcha-com-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryorcha-com/openapi/tryorcha-com-folders-api-openapi.yml
- filename: tryorcha-com-ingestion-api-openapi.yml
  format: yaml
  label: Orcha Ingestion API
  slug: tryorcha-com-ingestion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryorcha-com/openapi/tryorcha-com-ingestion-api-openapi.yml
- filename: tryorcha-com-memories-api-openapi.yml
  format: yaml
  label: Orcha Memories API
  slug: tryorcha-com-memories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryorcha-com/openapi/tryorcha-com-memories-api-openapi.yml
- filename: tryorcha-com-retrieval-api-openapi.yml
  format: yaml
  label: Orcha Retrieval API
  slug: tryorcha-com-retrieval-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryorcha-com/openapi/tryorcha-com-retrieval-api-openapi.yml
- filename: tryorcha-com-structured-databases-api-openapi.yml
  format: yaml
  label: Orcha Structured databases API
  slug: tryorcha-com-structured-databases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryorcha-com/openapi/tryorcha-com-structured-databases-api-openapi.yml
auth_types: []
description: Authentication methods for Orcha as documented
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Orcha Authentication
name_suffix: Authentication
oauth_flows: []
overview: Orcha declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Orcha
provider_slug: tryorcha-com
scheme_count: 2
schemes:
- evidence: 'Authorization: Bearer orca_your_token_here'
  header: Authorization
  how_to_obtain: Create a token on the API Tokens page; the token starts with orca_ and is shown only once.
  location: header
  name: Bearer token
  type: http-bearer
- evidence: Desktop clients connect to https://app.tryorcha.com/mcp over OAuth.
  how_to_obtain: The client opens the Orcha sign‑in page and the user consents on a screen; no explicit token endpoint is documented.
  name: OAuth2 (MCP)
  type: oauth2
slug: tryorcha-com-authentication
source_filename: tryorcha-com-authentication.yml
source_heading: Authentication Profile
source_url: https://www.tryorcha.com/docs/concepts/tokens
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.tryorcha.com/docs/concepts/tokens\nsources:\n- https://www.tryorcha.com/docs/concepts/tokens\n- https://www.tryorcha.com/docs/quickstart\n- https://www.tryorcha.com/docs/guides/setup-prompt\ndescription: Authentication methods for Orcha as documented\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: 'Authorization: Bearer orca_your_token_here'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a token on the API Tokens page; the token starts with orca_ and is shown only once.\n- type: oauth2\n  name: OAuth2 (MCP)\n  evidence: Desktop clients connect to https://app.tryorcha.com/mcp over OAuth.\n  how_to_obtain: The client opens the Orcha sign‑in page and the user consents on a screen; no explicit token endpoint is documented.\ndocs: https://www.tryorcha.com/docs/concepts/tokens\n"
source_yaml_url: https://artifacts.apis.io/tryorcha-com/authentication/tryorcha-com-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Knowledge
- Collaboration
- Platform
- Context
---
