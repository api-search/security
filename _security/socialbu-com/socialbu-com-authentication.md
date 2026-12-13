---
anonymous_access: false
api_key_in: []
api_specs:
- filename: socialbu-com-accounts-api-openapi.yml
  format: yaml
  label: SocialBu Accounts API
  slug: socialbu-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialbu-com/openapi/socialbu-com-accounts-api-openapi.yml
- filename: socialbu-com-advocacy-api-openapi.yml
  format: yaml
  label: SocialBu Advocacy API
  slug: socialbu-com-advocacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialbu-com/openapi/socialbu-com-advocacy-api-openapi.yml
- filename: socialbu-com-ai-tools-api-openapi.yml
  format: yaml
  label: SocialBu AI Tools API
  slug: socialbu-com-ai-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialbu-com/openapi/socialbu-com-ai-tools-api-openapi.yml
- filename: socialbu-com-authentication-api-openapi.yml
  format: yaml
  label: SocialBu Authentication API
  slug: socialbu-com-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialbu-com/openapi/socialbu-com-authentication-api-openapi.yml
- filename: socialbu-com-content-generation-api-openapi.yml
  format: yaml
  label: SocialBu Content Generation API
  slug: socialbu-com-content-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialbu-com/openapi/socialbu-com-content-generation-api-openapi.yml
- filename: socialbu-com-curation-api-openapi.yml
  format: yaml
  label: SocialBu Curation API
  slug: socialbu-com-curation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialbu-com/openapi/socialbu-com-curation-api-openapi.yml
- filename: socialbu-com-insights-api-openapi.yml
  format: yaml
  label: SocialBu Insights API
  slug: socialbu-com-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialbu-com/openapi/socialbu-com-insights-api-openapi.yml
- filename: socialbu-com-media-upload-api-openapi.yml
  format: yaml
  label: SocialBu Media Upload API
  slug: socialbu-com-media-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialbu-com/openapi/socialbu-com-media-upload-api-openapi.yml
- filename: socialbu-com-notifications-api-openapi.yml
  format: yaml
  label: SocialBu Notifications API
  slug: socialbu-com-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialbu-com/openapi/socialbu-com-notifications-api-openapi.yml
- filename: socialbu-com-posts-api-openapi.yml
  format: yaml
  label: SocialBu Posts API
  slug: socialbu-com-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialbu-com/openapi/socialbu-com-posts-api-openapi.yml
- filename: socialbu-com-queues-api-openapi.yml
  format: yaml
  label: SocialBu Queues API
  slug: socialbu-com-queues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialbu-com/openapi/socialbu-com-queues-api-openapi.yml
- filename: socialbu-com-social-inbox-api-openapi.yml
  format: yaml
  label: SocialBu Social Inbox API
  slug: socialbu-com-social-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialbu-com/openapi/socialbu-com-social-inbox-api-openapi.yml
- filename: socialbu-com-social-listening-api-openapi.yml
  format: yaml
  label: SocialBu Social Listening API
  slug: socialbu-com-social-listening-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialbu-com/openapi/socialbu-com-social-listening-api-openapi.yml
- filename: socialbu-com-tags-api-openapi.yml
  format: yaml
  label: SocialBu Tags API
  slug: socialbu-com-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialbu-com/openapi/socialbu-com-tags-api-openapi.yml
- filename: socialbu-com-team-api-openapi.yml
  format: yaml
  label: SocialBu Team API
  slug: socialbu-com-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialbu-com/openapi/socialbu-com-team-api-openapi.yml
auth_types: []
description: Authentication methods for SocialBu as described on the documentation pages.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: SocialBu Authentication
name_suffix: Authentication
oauth_flows: []
overview: SocialBu declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: SocialBu
provider_slug: socialbu-com
scheme_count: 2
schemes:
- authorize_url: https://socialbu.com/oauth/authorize?response_type=code&client_id=CLIENT_ID&redirect_uri=ENCODED_REDIRECT_URI&state=RANDOM_STATE&code_challenge=PKCE_CHALLENGE&code_challenge_method=S256&resource=https%3A%2F%2Fsocialbu.com%2Fmcp
  evidence: The supported agent flow is OAuth 2.0 authorization code with PKCE.
  flows:
  - authorization_code
  how_to_obtain: Register an OAuth client via POST https://socialbu.com/oauth/register to receive a client_id (and client_secret for confidential clients). Then follow the authorization code with PKCE flow to obtain access and refresh tokens.
  name: SocialBu MCP OAuth
  type: oauth2
- evidence: 'Send the API token as Authorization: Bearer API_TOKEN.'
  header: Authorization
  how_to_obtain: Generate or regenerate the token from SocialBu Settings → Developers & API at https://socialbu.com/app/settings#developers and provide it securely to the integration.
  location: header
  name: SocialBu REST API token
  type: http-bearer
slug: socialbu-com-authentication
source_filename: socialbu-com-authentication.yml
source_heading: Authentication Profile
source_url: https://socialbu.com/auth.md
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://socialbu.com/auth.md\nsources:\n- https://socialbu.com/auth.md\n- https://socialbu.com/auth/register\n- https://help.socialbu.com/getting-started-at-socialbu\ndescription: Authentication methods for SocialBu as described on the documentation pages.\nschemes:\n- type: oauth2\n  name: SocialBu MCP OAuth\n  evidence: The supported agent flow is OAuth 2.0 authorization code with PKCE.\n  flows:\n  - authorization_code\n  authorize_url: https://socialbu.com/oauth/authorize?response_type=code&client_id=CLIENT_ID&redirect_uri=ENCODED_REDIRECT_URI&state=RANDOM_STATE&code_challenge=PKCE_CHALLENGE&code_challenge_method=S256&resource=https%3A%2F%2Fsocialbu.com%2Fmcp\n  how_to_obtain: Register an OAuth client via POST https://socialbu.com/oauth/register to receive a client_id (and client_secret for confidential\n    clients). Then follow the authorization code with PKCE flow to obtain\
  \ access and refresh tokens.\n- type: http-bearer\n  name: SocialBu REST API token\n  evidence: 'Send the API token as Authorization: Bearer API_TOKEN.'\n  location: header\n  header: Authorization\n  how_to_obtain: Generate or regenerate the token from SocialBu Settings → Developers & API at https://socialbu.com/app/settings#developers and\n    provide it securely to the integration.\ndocs: https://socialbu.com/auth.md\n"
source_yaml_url: https://artifacts.apis.io/socialbu-com/authentication/socialbu-com-authentication.yml
summary_line: 2 schemes
tags:
- Social Media Management
- Artificial Intelligence
- Scheduling
- Team Collaboration
- Analytics
- Automation
---
