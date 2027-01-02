---
anonymous_access: false
api_key_in: []
api_specs:
- filename: readient-dev-ai-agents-api-openapi.yml
  format: yaml
  label: Readient AI agents API
  slug: readient-dev-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readient-dev/openapi/readient-dev-ai-agents-api-openapi.yml
- filename: readient-dev-ai-visits-api-openapi.yml
  format: yaml
  label: Readient AI visits API
  slug: readient-dev-ai-visits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readient-dev/openapi/readient-dev-ai-visits-api-openapi.yml
- filename: readient-dev-by-a-link-alone-api-openapi.yml
  format: yaml
  label: Readient By a link alone API
  slug: readient-dev-by-a-link-alone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readient-dev/openapi/readient-dev-by-a-link-alone-api-openapi.yml
- filename: readient-dev-changes-api-openapi.yml
  format: yaml
  label: Readient Changes API
  slug: readient-dev-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readient-dev/openapi/readient-dev-changes-api-openapi.yml
- filename: readient-dev-checks-api-openapi.yml
  format: yaml
  label: Readient Checks API
  slug: readient-dev-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readient-dev/openapi/readient-dev-checks-api-openapi.yml
- filename: readient-dev-files-and-pages-api-openapi.yml
  format: yaml
  label: Readient Files and pages API
  slug: readient-dev-files-and-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readient-dev/openapi/readient-dev-files-and-pages-api-openapi.yml
- filename: readient-dev-pages-and-search-api-openapi.yml
  format: yaml
  label: Readient Pages and search API
  slug: readient-dev-pages-and-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readient-dev/openapi/readient-dev-pages-and-search-api-openapi.yml
- filename: readient-dev-rules-for-ai-api-openapi.yml
  format: yaml
  label: Readient Rules for AI API
  slug: readient-dev-rules-for-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readient-dev/openapi/readient-dev-rules-for-ai-api-openapi.yml
- filename: readient-dev-updates-api-openapi.yml
  format: yaml
  label: Readient Updates API
  slug: readient-dev-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readient-dev/openapi/readient-dev-updates-api-openapi.yml
- filename: readient-dev-your-sites-api-openapi.yml
  format: yaml
  label: Readient Your sites API
  slug: readient-dev-your-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/readient-dev/openapi/readient-dev-your-sites-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Readient Authentication
name_suffix: Authentication
oauth_flows: []
overview: Readient secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Readient
provider_slug: readient-dev
scheme_count: 1
schemes:
- description: A key made at https://readient.dev/app/api. It starts with rdt_. Its scope is read, or read and write.
  header: 'Authorization: Bearer'
  issuance: The site owner creates the key at https://readient.dev/app/api after signing in with an emailed link; the key is shown once.
  key_prefix: rdt_
  name: key
  revocation: Delete it at any moment; it stops at once.
  scheme: bearer
  scopes:
  - read
  - read and write
  sources:
  - openapi/readient-dev-openapi.yml
  type: http
slug: readient-dev-authentication
source_filename: readient-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://readient.dev/auth.md\nsummary:\n  types:\n  - http\nschemes:\n- name: key\n  type: http\n  scheme: bearer\n  description: A key made at https://readient.dev/app/api. It starts with rdt_. Its scope is read, or read and write.\n  sources:\n  - openapi/readient-dev-openapi.yml\n  key_prefix: rdt_\n  scopes:\n  - read\n  - read and write\n  header: 'Authorization: Bearer'\n  issuance: The site owner creates the key at https://readient.dev/app/api after signing in with an emailed link; the key is shown once.\n  revocation: Delete it at any moment; it stops at once.\ndocs: https://readient.dev/auth.md\nanonymous_access:\n- MCP server https://readient.dev/mcp (no sign-in)\n- API checks, agents, files and changes (no key)\nprotected_resource_metadata: https://readient.dev/.well-known/oauth-protected-resource/api/v1\nsandbox_key: rdt_try_demo_readient_dev_public_key (public, reads demo.readient.dev only)\n"
source_yaml_url: https://artifacts.apis.io/readient-dev/authentication/readient-dev-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- AI Agents
- Agent Readiness
- llms.txt
- Markdown
- Web Crawlers
- MCP
- Developer Tools
---
