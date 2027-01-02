---
anonymous_access: true
api_key_in: []
api_specs:
- filename: simplejacks-ai-guides-api-openapi.yml
  format: yaml
  label: Simple Jacks Guides API
  slug: simplejacks-ai-guides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplejacks-ai/openapi/simplejacks-ai-guides-api-openapi.yml
- filename: simplejacks-ai-routing-api-openapi.yml
  format: yaml
  label: Simple Jacks Routing API
  slug: simplejacks-ai-routing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplejacks-ai/openapi/simplejacks-ai-routing-api-openapi.yml
- filename: simplejacks-ai-search-api-openapi.yml
  format: yaml
  label: Simple Jacks Search API
  slug: simplejacks-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplejacks-ai/openapi/simplejacks-ai-search-api-openapi.yml
- filename: simplejacks-ai-sources-api-openapi.yml
  format: yaml
  label: Simple Jacks Sources API
  slug: simplejacks-ai-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplejacks-ai/openapi/simplejacks-ai-sources-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Simple Jacks Authentication
name_suffix: Authentication
oauth_flows: []
overview: Simple Jacks declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Simple Jacks
provider_slug: simplejacks-ai
scheme_count: 2
schemes:
- applies_to:
  - https://simplejacks.ai/api/v1
  - https://simplejacks.ai/api/mcp/
  - https://simplejacks.ai/api/mcp-readonly/
  - https://app.ca-software-tax.guides.simplejacks.ai/api/mcp
  - https://jackbot.simplejacks.ai/mcp
  name: public
  type: none
- applies_to:
  - authenticated Pro workspace connectors (when enabled)
  authorization_server: https://clerk.simplejacks.ai
  bearer_methods:
  - header
  flavor: OAuth 2.1
  name: clerk-oauth
  scopes:
  - openid
  - profile
  - email
  type: oauth2
slug: simplejacks-ai-authentication
source_filename: simplejacks-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://simplejacks.ai/developers/\n- https://simplejacks.ai/.well-known/oauth-protected-resource\n- https://simplejacks.ai/.well-known/mcp/server-card.json\ndocs: https://simplejacks.ai/developers/\nsummary: Public guide discovery (REST /api/v1 and the MCP hubs) requires no authentication. Authenticated Pro workspace connectors use Clerk OAuth 2.1 when enabled, per RFC 9728 metadata. Member sign-in to the apps is by e-mailed code or passkey, with no password.\nschemes:\n- name: public\n  type: none\n  applies_to:\n  - https://simplejacks.ai/api/v1\n  - https://simplejacks.ai/api/mcp/\n  - https://simplejacks.ai/api/mcp-readonly/\n  - https://app.ca-software-tax.guides.simplejacks.ai/api/mcp\n  - https://jackbot.simplejacks.ai/mcp\n- name: clerk-oauth\n  type: oauth2\n  flavor: OAuth 2.1\n  authorization_server: https://clerk.simplejacks.ai\n  bearer_methods:\n  - header\n  scopes:\n  - openid\n  - profile\n  - email\n \
  \ applies_to:\n  - authenticated Pro workspace connectors (when enabled)\n"
source_yaml_url: https://artifacts.apis.io/simplejacks-ai/authentication/simplejacks-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Tax
- Accounting
- Sales Tax
- California
- Software Tax
- MCP
- Agent Skills
- Guides
- Bookkeeping
---
