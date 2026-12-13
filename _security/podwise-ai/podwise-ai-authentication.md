---
anonymous_access: false
api_key_in: []
api_specs:
- filename: podwise-ai-openapi-generated.yml
  format: yaml
  label: Podwise API
  slug: podwise-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/podwise-ai/openapi/_ae-authored/podwise-ai-openapi-generated.yml
auth_types: []
description: Podwise supports API access tokens (Bearer) and OAuth for AI apps.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Podwise Authentication
name_suffix: Authentication
oauth_flows: []
overview: Podwise declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Podwise
provider_slug: podwise-ai
scheme_count: 1
schemes:
- evidence: The hosted MCP server at https://mcp.podwise.ai/mcp authorizes apps with OAuth.
  how_to_obtain: When an app connects for the first time, it opens a Podwise page in the browser, signs in, and clicks Allow to receive a grant.
  name: MCP OAuth
  type: oauth2
slug: podwise-ai-authentication
source_filename: podwise-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://podwise.ai/docs/authentication
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://podwise.ai/docs/authentication\nsources:\n- https://podwise.ai/docs/authentication\n- https://podwise.ai/docs/open-api-v1\n- https://podwise.ai/docs/open-api-v1/basics/authorization\n- https://podwise.ai/docs/quickstart\ndescription: Podwise supports API access tokens (Bearer) and OAuth for AI apps.\nschemes:\n- type: oauth2\n  name: MCP OAuth\n  evidence: The hosted MCP server at https://mcp.podwise.ai/mcp authorizes apps with OAuth.\n  how_to_obtain: When an app connects for the first time, it opens a Podwise page in the browser, signs in, and clicks Allow to receive a grant.\ndocs: https://podwise.ai/docs/authentication\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/podwise-ai/authentication/podwise-ai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Podcasts
- Summarization
- Transcripts
---
