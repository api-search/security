---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods for Sendinel
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Sendinel Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sendinel declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Sendinel
provider_slug: sendinel-ai
scheme_count: 2
schemes:
- evidence: Your Sendinel API key is in Settings → Developer . It starts with snk_ .
  header: Authorization
  how_to_obtain: Create a key in Settings → Developer → Create Key
  location: header
  name: Sendinel API Key
  type: apiKey
- authorize_url: https://sendinel.ai/oauth/authorize
  evidence: authorization_endpoint":"https://sendinel.ai/oauth/authorize","token_endpoint":"https://sendinel.ai/oauth/token"
  header: Authorization
  how_to_obtain: User authorizes via the authorization endpoint; no client secret required (token_endpoint_auth_methods_supported includes "none")
  location: header
  name: OAuth 2.0
  scopes:
  - ab-testing
  - advisor
  - agent-mailboxes
  - ai-work
  - analytics
  - approvals
  - automations
  - brand_kit
  - campaigns
  - cloud-import
  - compound
  - connector
  - contacts
  - content
  - data
  - data-proposals
  - delivery-ops
  - drafts
  - forms
  - gdpr
  - landing-pages
  - lists
  - newsletters
  - org
  - segments
  - short-links
  - signatures
  - sites
  - skills
  - sms
  - social-posts
  - surveys
  - templates
  - warmup
  - webhooks
  - read
  - write
  - admin
  token_url: https://sendinel.ai/oauth/token
  type: oauth2
slug: sendinel-ai-authentication
source_filename: sendinel-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://sendinel.ai/.well-known/oauth-authorization-server
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://sendinel.ai/.well-known/oauth-authorization-server\nsources:\n- https://sendinel.ai/.well-known/oauth-authorization-server\n- https://sendinel.ai/.well-known/oauth-protected-resource\n- https://sendinel.ai/getting-started\ndescription: Authentication methods for Sendinel\nschemes:\n- type: apiKey\n  name: Sendinel API Key\n  evidence: Your Sendinel API key is in Settings → Developer . It starts with snk_ .\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key in Settings → Developer → Create Key\n- type: oauth2\n  name: OAuth 2.0\n  evidence: authorization_endpoint\":\"https://sendinel.ai/oauth/authorize\",\"token_endpoint\":\"https://sendinel.ai/oauth/token\"\n  location: header\n  header: Authorization\n  token_url: https://sendinel.ai/oauth/token\n  authorize_url: https://sendinel.ai/oauth/authorize\n  scopes:\n  - ab-testing\n  - advisor\n  - agent-mailboxes\n\
  \  - ai-work\n  - analytics\n  - approvals\n  - automations\n  - brand_kit\n  - campaigns\n  - cloud-import\n  - compound\n  - connector\n  - contacts\n  - content\n  - data\n  - data-proposals\n  - delivery-ops\n  - drafts\n  - forms\n  - gdpr\n  - landing-pages\n  - lists\n  - newsletters\n  - org\n  - segments\n  - short-links\n  - signatures\n  - sites\n  - skills\n  - sms\n  - social-posts\n  - surveys\n  - templates\n  - warmup\n  - webhooks\n  - read\n  - write\n  - admin\n  how_to_obtain: User authorizes via the authorization endpoint; no client secret required (token_endpoint_auth_methods_supported includes \"none\")\ndocs: https://sendinel.ai/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/sendinel-ai/authentication/sendinel-ai-authentication.yml
summary_line: 2 schemes
tags:
- Email
- Artificial Intelligence
- Marketing
- Automation
- Software-as-a-Service
---
