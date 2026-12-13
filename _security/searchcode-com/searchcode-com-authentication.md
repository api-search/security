---
anonymous_access: false
api_key_in: []
api_specs:
- filename: searchcode-com-code-analyze-api-openapi.yml
  format: yaml
  label: Searchcode Code Analyze API
  slug: searchcode-com-code-analyze-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchcode-com/openapi/searchcode-com-code-analyze-api-openapi.yml
- filename: searchcode-com-code-file-tree-api-openapi.yml
  format: yaml
  label: Searchcode Code File Tree API
  slug: searchcode-com-code-file-tree-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchcode-com/openapi/searchcode-com-code-file-tree-api-openapi.yml
- filename: searchcode-com-code-find-usages-api-openapi.yml
  format: yaml
  label: Searchcode Code Find Usages API
  slug: searchcode-com-code-find-usages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchcode-com/openapi/searchcode-com-code-find-usages-api-openapi.yml
- filename: searchcode-com-code-get-file-api-openapi.yml
  format: yaml
  label: Searchcode Code Get File API
  slug: searchcode-com-code-get-file-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchcode-com/openapi/searchcode-com-code-get-file-api-openapi.yml
- filename: searchcode-com-code-get-files-api-openapi.yml
  format: yaml
  label: Searchcode Code Get Files API
  slug: searchcode-com-code-get-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchcode-com/openapi/searchcode-com-code-get-files-api-openapi.yml
- filename: searchcode-com-code-get-findings-api-openapi.yml
  format: yaml
  label: Searchcode Code Get Findings API
  slug: searchcode-com-code-get-findings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchcode-com/openapi/searchcode-com-code-get-findings-api-openapi.yml
- filename: searchcode-com-code-search-api-openapi.yml
  format: yaml
  label: Searchcode Code Search API
  slug: searchcode-com-code-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchcode-com/openapi/searchcode-com-code-search-api-openapi.yml
auth_types: []
description: Authentication methods documented for Searchcode Enterprise
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Searchcode Authentication
name_suffix: Authentication
oauth_flows: []
overview: Searchcode declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Searchcode
provider_slug: searchcode-com
scheme_count: 2
schemes:
- evidence: The client registers itself, opens a browser, you approve, and it holds a token.
  header: Authorization
  how_to_obtain: Run `claude mcp add` which performs dynamic registration and opens a browser for user approval.
  location: header
  name: OAuth token (MCP client)
  type: http-bearer
- evidence: 'curl -H "Authorization: Bearer $SEARCHCODE_TOKEN" \ https://searchcode.example.com/api/v1/repos'
  header: Authorization
  how_to_obtain: Create a personal API key in the UI at /account; the key is shown once.
  location: header
  name: Personal API key
  type: http-bearer
slug: searchcode-com-authentication
source_filename: searchcode-com-authentication.yml
source_heading: Authentication Profile
source_url: https://searchcode.com/enterprise/docs/credentials/
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://searchcode.com/enterprise/docs/credentials/\nsources:\n- https://searchcode.com/enterprise/docs/credentials/\n- https://searchcode.com/enterprise/docs/security/sign-in/\ndescription: Authentication methods documented for Searchcode Enterprise\nschemes:\n- type: http-bearer\n  name: OAuth token (MCP client)\n  evidence: The client registers itself, opens a browser, you approve, and it holds a token.\n  location: header\n  header: Authorization\n  how_to_obtain: Run `claude mcp add` which performs dynamic registration and opens a browser for user approval.\n- type: http-bearer\n  name: Personal API key\n  evidence: 'curl -H \"Authorization: Bearer $SEARCHCODE_TOKEN\" \\ https://searchcode.example.com/api/v1/repos'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a personal API key in the UI at /account; the key is shown once.\ndocs: https://searchcode.com/enterprise/docs/credentials/\n\
  note: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/searchcode-com/authentication/searchcode-com-authentication.yml
summary_line: 2 schemes
tags:
- Code Intelligence
- Search
- LLM
- Developer Tools
---
