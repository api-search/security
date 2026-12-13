---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sociahive-com-openapi-generated.yml
  format: yaml
  label: SociaHive API
  slug: sociahive-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sociahive-com/openapi/_ae-authored/sociahive-com-openapi-generated.yml
auth_types: []
description: Authentication methods for SociaHive API
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: SociaHive Authentication
name_suffix: Authentication
oauth_flows: []
overview: SociaHive declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: SociaHive
provider_slug: sociahive-com
scheme_count: 3
schemes:
- evidence: 'Send the key as Authorization: Bearer sk_... or as X-API-Key: sk_... . Either header works.'
  header: Authorization
  how_to_obtain: Create a key in Settings → API Keys in the SociaHive dashboard.
  location: header
  name: API Key
  type: apiKey
- evidence: 'Send the key as Authorization: Bearer sk_... or as X-API-Key: sk_... . Either header works.'
  header: X-API-Key
  how_to_obtain: Create a key in Settings → API Keys in the SociaHive dashboard.
  location: header
  name: API Key (alternative header)
  type: apiKey
- authorize_url: https://www.sociahive.com/api/oauth/authorize
  evidence: 'For multi-user applications where each end‑user should authorize SociaHive access themselves, use OAuth 2.1 with Dynamic Client Registration:'
  flows:
  - authorization_code
  how_to_obtain: Register a client dynamically via https://www.sociahive.com/api/oauth/register and then follow the OAuth 2.1 authorization flow.
  name: OAuth 2.1
  type: oauth2
slug: sociahive-com-authentication
source_filename: sociahive-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.sociahive.com/docs/setup-guide
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.sociahive.com/docs/setup-guide\nsources:\n- https://docs.sociahive.com/docs/setup-guide\n- https://docs.sociahive.com/docs/developer-quickstart\ndescription: Authentication methods for SociaHive API\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: 'Send the key as Authorization: Bearer sk_... or as X-API-Key: sk_... . Either header works.'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key in Settings → API Keys in the SociaHive dashboard.\n- type: apiKey\n  name: API Key (alternative header)\n  evidence: 'Send the key as Authorization: Bearer sk_... or as X-API-Key: sk_... . Either header works.'\n  location: header\n  header: X-API-Key\n  how_to_obtain: Create a key in Settings → API Keys in the SociaHive dashboard.\n- type: oauth2\n  name: OAuth 2.1\n  evidence: 'For multi-user applications where each end‑user should authorize SociaHive\
  \ access themselves, use OAuth 2.1 with Dynamic Client Registration:'\n  flows:\n  - authorization_code\n  authorize_url: https://www.sociahive.com/api/oauth/authorize\n  how_to_obtain: Register a client dynamically via https://www.sociahive.com/api/oauth/register and then follow the OAuth 2.1 authorization flow.\ndocs: https://docs.sociahive.com/docs/setup-guide\n"
source_yaml_url: https://artifacts.apis.io/sociahive-com/authentication/sociahive-com-authentication.yml
summary_line: 3 schemes
tags:
- Artificial Intelligence
- Social Media
- Automation
- Marketing
- Software-as-a-Service
---
