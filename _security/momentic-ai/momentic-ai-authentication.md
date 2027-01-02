---
anonymous_access: false
api_key_in: []
api_specs:
- filename: momentic-ai-analytics-api-openapi.yml
  format: yaml
  label: Momentic Analytics API
  slug: momentic-ai-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/momentic-ai/openapi/momentic-ai-analytics-api-openapi.yml
auth_types: []
description: Authentication methods published for Momentic
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Momentic Authentication
name_suffix: Authentication
oauth_flows: []
overview: Momentic declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Momentic
provider_slug: momentic-ai
scheme_count: 2
schemes:
- evidence: 'Send the organization API key in an `Authorization` header on every request:'
  header: Authorization
  location: header
  name: Authorization
  type: apiKey
- evidence: For browser-based clients, use OAuth 2.1 with PKCE against https://auth.momentic.ai.
  name: OAuth2
  type: oauth2
slug: momentic-ai-authentication
source_filename: momentic-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://mcp.momentic.ai/.well-known/oauth-protected-resource
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://mcp.momentic.ai/.well-known/oauth-protected-resource\nsources:\n- https://mcp.momentic.ai/.well-known/oauth-protected-resource\n- https://momentic.ai/docs/account/api-keys-and-team\n- https://momentic.ai/auth.md\n- https://momentic.ai/developers\ndescription: Authentication methods published for Momentic\nschemes:\n- type: apiKey\n  name: Authorization\n  evidence: 'Send the organization API key in an `Authorization` header on every request:'\n  location: header\n  header: Authorization\n- type: oauth2\n  name: OAuth2\n  evidence: For browser-based clients, use OAuth 2.1 with PKCE against https://auth.momentic.ai.\ndocs: https://mcp.momentic.ai/.well-known/oauth-protected-resource\n"
source_yaml_url: https://artifacts.apis.io/momentic-ai/authentication/momentic-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Testing
- QA
- Artificial Intelligence
- Test Automation
- Mobile Testing
- Developer Tools
---
