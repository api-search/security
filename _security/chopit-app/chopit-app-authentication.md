---
anonymous_access: true
api_key_in: []
api_specs:
- filename: chopit-app-openapi-original.json
  format: json
  label: Chop it Public REST API
  slug: chopit-app-public-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chopit-app/openapi/_original/chopit-app-openapi-original.json
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Chop it AI Ltd Authentication
name_suffix: Authentication
oauth_flows: []
overview: Chop it AI Ltd declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Chop it AI Ltd
provider_slug: chopit-app
scheme_count: 2
schemes:
- applies_to: Public REST API (search, lookup, health) and anonymous MCP recipe search
  name: none
  type: none
- applies_to: MCP account tools
  authorization_url: https://elirehiikubpbfyjzwky.supabase.co/auth/v1/oauth/authorize
  bearer: 'Authorization: Bearer <access_token>'
  flow: authorizationCode
  name: oauth2
  pkce: S256
  protected_resource_metadata: https://chopit.app/.well-known/oauth-protected-resource
  registration: Dynamic Client Registration (RFC 7591) at https://elirehiikubpbfyjzwky.supabase.co/auth/v1/oauth/clients/register
  token_url: https://elirehiikubpbfyjzwky.supabase.co/auth/v1/oauth/token
  type: oauth2
slug: chopit-app-authentication
source_filename: chopit-app-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Chop it authentication\ngenerated: '2026-12-11'\nmethod: searched\nsource: https://chopit.app/auth.md\ndocs: https://chopit.app/auth.md\nschemes:\n- name: none\n  type: none\n  applies_to: Public REST API (search, lookup, health) and anonymous MCP recipe search\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  applies_to: MCP account tools\n  authorization_url: https://elirehiikubpbfyjzwky.supabase.co/auth/v1/oauth/authorize\n  token_url: https://elirehiikubpbfyjzwky.supabase.co/auth/v1/oauth/token\n  registration: Dynamic Client Registration (RFC 7591) at https://elirehiikubpbfyjzwky.supabase.co/auth/v1/oauth/clients/register\n  protected_resource_metadata: https://chopit.app/.well-known/oauth-protected-resource\n  bearer: 'Authorization: Bearer <access_token>'\n"
source_yaml_url: https://artifacts.apis.io/chopit-app/authentication/chopit-app-authentication.yml
summary_line: 2 schemes
tags:
- Recipes
- Meal Planning
- Food
- Search
- MCP
- Shopping Lists
- Consumer
---
