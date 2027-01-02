---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Backbone Authentication
name_suffix: Authentication
oauth_flows: []
overview: Backbone declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Backbone
provider_slug: back-bone-io
scheme_count: 1
schemes:
- authorization_endpoint: https://kkerkopfsoxzmslmetzc.supabase.co/auth/v1/oauth/authorize
  bearer_methods:
  - header
  dynamic_client_registration: https://kkerkopfsoxzmslmetzc.supabase.co/auth/v1/oauth/clients/register (advertised in authorization-server metadata; not called)
  flow: authorizationCode (OAuth 2.1, browser sign-in with a Backbone account, then Allow)
  id: backbone-oauth
  note: Gemini Enterprise integrations request a client ID and secret from Backbone by email (docs). No API keys are issued; there is no public REST API yet.
  protected_resource_metadata: https://back-bone.io/.well-known/oauth-protected-resource
  surface: MCP connector https://back-bone.io/api/mcp
  token_endpoint: https://kkerkopfsoxzmslmetzc.supabase.co/auth/v1/oauth/token
  type: oauth2
slug: back-bone-io-authentication
source_filename: back-bone-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://back-bone.io/en/docs/connect\n- https://back-bone.io/.well-known/oauth-protected-resource\n- https://kkerkopfsoxzmslmetzc.supabase.co/auth/v1/.well-known/oauth-authorization-server\ndocs: https://back-bone.io/en/docs/connect\nname: Backbone authentication\nschemes:\n- id: backbone-oauth\n  type: oauth2\n  surface: MCP connector https://back-bone.io/api/mcp\n  flow: authorizationCode (OAuth 2.1, browser sign-in with a Backbone account, then Allow)\n  authorization_endpoint: https://kkerkopfsoxzmslmetzc.supabase.co/auth/v1/oauth/authorize\n  token_endpoint: https://kkerkopfsoxzmslmetzc.supabase.co/auth/v1/oauth/token\n  dynamic_client_registration: https://kkerkopfsoxzmslmetzc.supabase.co/auth/v1/oauth/clients/register (advertised in authorization-server\n    metadata; not called)\n  bearer_methods:\n  - header\n  protected_resource_metadata: https://back-bone.io/.well-known/oauth-protected-resource\n  note: Gemini\
  \ Enterprise integrations request a client ID and secret from Backbone by email (docs). No API keys are issued;\n    there is no public REST API yet.\napi_keys: false\n"
source_yaml_url: https://artifacts.apis.io/back-bone-io/authentication/back-bone-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Invoicing
- Time Tracking
- Accounting
- Bookkeeping
- E-Invoicing
- MCP
- AI Agents
- Germany
- Austria
---
