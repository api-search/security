---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: BrowserBox Authentication
name_suffix: Authentication
oauth_flows: []
overview: BrowserBox declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: BrowserBox
provider_slug: browserbox-io
scheme_count: 3
schemes:
- applies_to: https://agents.browserbox.io/oauth/mcp
  authorization_endpoint: https://auth.agents.browserbox.io/auth
  bearer_methods:
  - header
  evidence: 'Docs: "Sign-in happens on our issuer at auth.agents.browserbox.io using the standard OAuth authorization-code flow with PKCE. Your assistant receives a token for your account only; it never sees your password." Users sign in with an emailed code.'
  flow: authorizationCode
  issuer: https://auth.agents.browserbox.io
  metadata: https://auth.agents.browserbox.io/.well-known/oauth-authorization-server
  name: Bumblebeez OAuth
  pkce: S256
  protected_resource_metadata: https://agents.browserbox.io/.well-known/oauth-protected-resource/oauth/mcp
  registration_endpoint: https://auth.agents.browserbox.io/reg
  scopes:
  - browser:use
  token_endpoint: https://auth.agents.browserbox.io/token
  type: oauth2
- applies_to: https://agents.browserbox.io/mcp
  evidence: 'MCP Registry ai.bumblebeez/browser 0.1.0/0.1.1: "Bearer authorization header for the Bumblebeez credential you were issued." Superseded by the OAuth endpoint from 0.1.2.'
  name: Bumblebeez issued credential (legacy)
  scheme: bearer
  type: http
- applies_to: self-hosted BrowserBox server
  evidence: 'Embedding chapter (https://docs.browserbox.io/embedding/): "your application authenticates the user and delivers the BrowserBox session link to that authorized client"; examples pass login-link="https://localhost:8888/login?token=...".'
  in: query
  name: BrowserBox session login link
  type: apiKey
slug: browserbox-io-authentication
source_filename: browserbox-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: BrowserBox authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://bumblebeez.ai/docs\ndocs: https://bumblebeez.ai/docs\nschemes:\n- name: Bumblebeez OAuth\n  type: oauth2\n  applies_to: https://agents.browserbox.io/oauth/mcp\n  flow: authorizationCode\n  pkce: S256\n  issuer: https://auth.agents.browserbox.io\n  authorization_endpoint: https://auth.agents.browserbox.io/auth\n  token_endpoint: https://auth.agents.browserbox.io/token\n  registration_endpoint: https://auth.agents.browserbox.io/reg\n  metadata: https://auth.agents.browserbox.io/.well-known/oauth-authorization-server\n  protected_resource_metadata: https://agents.browserbox.io/.well-known/oauth-protected-resource/oauth/mcp\n  bearer_methods: [header]\n  scopes: [browser:use]\n  evidence: 'Docs: \"Sign-in happens on our issuer at auth.agents.browserbox.io using the standard OAuth authorization-code flow with PKCE. Your assistant receives a token for your account only; it never sees your\
  \ password.\" Users sign in with an emailed code.'\n- name: Bumblebeez issued credential (legacy)\n  type: http\n  scheme: bearer\n  applies_to: https://agents.browserbox.io/mcp\n  evidence: 'MCP Registry ai.bumblebeez/browser 0.1.0/0.1.1: \"Bearer authorization header for the Bumblebeez credential you were issued.\" Superseded by the OAuth endpoint from 0.1.2.'\n- name: BrowserBox session login link\n  type: apiKey\n  in: query\n  applies_to: self-hosted BrowserBox server\n  evidence: 'Embedding chapter (https://docs.browserbox.io/embedding/): \"your application authenticates the user and delivers the BrowserBox session link to that authorized client\"; examples pass login-link=\"https://localhost:8888/login?token=...\".'\n"
source_yaml_url: https://artifacts.apis.io/browserbox-io/authentication/browserbox-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Remote Browser Isolation
- Browser
- Security
- MCP
- AI Agents
- Self-Hosted
- Web Components
---
