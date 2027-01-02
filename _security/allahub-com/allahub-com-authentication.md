---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: AI Marketing Representation Authentication
name_suffix: Authentication
oauth_flows: []
overview: AI Marketing Representation declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: AI Marketing Representation
provider_slug: allahub-com
scheme_count: 2
schemes:
- applies_to:
  - MCP order.create, order.list, order.answer, order.updateStatus
  - A2A endpoint https://api.allahub.com/@/a2a
  bearer_methods:
  - header
  dynamic_client_registration: RFC 7591
  flows:
  - clientCredentials
  metadata: https://api.allahub.com/.well-known/oauth-authorization-server
  name: agentOAuth
  protected_resource_metadata: https://api.allahub.com/.well-known/oauth-protected-resource
  registration_url: https://api.allahub.com/oauth/register
  scopes: 'none declared (agent card scopes: {})'
  token_lifetime: valid 1 h (llms.txt)
  token_url: https://api.allahub.com/oauth/token
  type: oauth2
- applies_to:
  - MCP server/discover and tools/list
  - public catalog, agent-cards and agent-directory GET endpoints
  name: anonymous
  type: none
slug: allahub-com-authentication
source_filename: allahub-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: AI Marketing Representation authentication\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://api.allahub.com/.well-known/oauth-authorization-server\ndocs: https://allahub.com/llms.txt\nschemes:\n- name: agentOAuth\n  type: oauth2\n  flows:\n  - clientCredentials\n  token_url: https://api.allahub.com/oauth/token\n  registration_url: https://api.allahub.com/oauth/register\n  dynamic_client_registration: RFC 7591\n  bearer_methods:\n  - header\n  token_lifetime: valid 1 h (llms.txt)\n  metadata: https://api.allahub.com/.well-known/oauth-authorization-server\n  protected_resource_metadata: https://api.allahub.com/.well-known/oauth-protected-resource\n  scopes: 'none declared (agent card scopes: {})'\n  applies_to:\n  - MCP order.create, order.list, order.answer, order.updateStatus\n  - A2A endpoint https://api.allahub.com/@/a2a\n- name: anonymous\n  type: none\n  applies_to:\n  - MCP server/discover and tools/list\n  - public catalog, agent-cards and agent-directory\
  \ GET endpoints\nhuman_sign_in: A person signs in on the site web chat with an email code (llms.txt).\n"
source_yaml_url: https://artifacts.apis.io/allahub-com/authentication/allahub-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- AI Agents
- A2A
- MCP
- Marketplace
- Marketing
- Dubai
- United Arab Emirates
- Local Services
---
